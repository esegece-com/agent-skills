# TsgcWpfDiagramPalette - Example

From the shipped demo `Diagram\FlowchartWpf\Program.cs`, trimmed to the parts that touch
`TsgcWpfDiagramPalette`. Open the demo for the whole program.

```csharp
using System;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Media;
using System.Windows.Threading;
using Microsoft.Win32;
using esegece.sgcDiagram;
using esegece.sgcUICore;
using FlowchartDemo;

        private readonly TsgcWpfDiagramPalette palDiagram;
        public TFRMFlowchartWpf(string aTestFile, string aSnapshotFile)
        {
            FTestFile = aTestFile;
            FSnapshotFile = aSnapshotFile;
            Title = "sgcDiagram FlowchartEditor (WPF)";
            Width = 1180;
            Height = 800;
            FEditor = new TFlowchartEditor(this);

            pnlTop = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(8) };
            Button btnOpen = DoButton("Open...");
            Button btnSave = DoButton("Save...");
            Button btnPNG = DoButton("Export PNG...");
            Button btnSVG = DoButton("Export SVG...");
            btnUndo = DoButton("Undo");
            btnRedo = DoButton("Redo");
            cbTool = DoCombo(TFlowchartEditor.CS_TOOLS, 96);
            btnZoomOut = DoButton("-");
            lblZoom = new TextBlock { Width = 44, TextAlignment = TextAlignment.Center, VerticalAlignment = VerticalAlignment.Center };
            pnlTop.Children.Add(lblZoom);
            btnZoomIn = DoButton("+");
            btnFit = DoButton("Fit");
            cbKind = DoCombo(TFlowchartEditor.CS_KINDS, 96);
            btnLayout = DoButton("Layered layout");
            btnLayout.Visibility = TFlowchartEditor.CS_LAYOUT_AVAILABLE ? Visibility.Visible : Visibility.Collapsed;
            cbTheme = DoCombo(TFlowchartEditor.CS_THEMES, 70);
            chkReadOnly = new CheckBox { Content = "Read only", VerticalAlignment = VerticalAlignment.Center,
                Margin = new Thickness(4, 0, 0, 0) };
            pnlTop.Children.Add(chkReadOnly);

            lblStatus = new TextBlock { Margin = new Thickness(8, 4, 8, 4) };
            palDiagram = new TsgcWpfDiagramPalette { Width = 170 };
            vwDiagram = new TsgcWpfDiagramView();
            DockPanel pnlMain = new DockPanel();
            DockPanel.SetDock(pnlTop, Dock.Top);
            DockPanel.SetDock(lblStatus, Dock.Bottom);
            DockPanel.SetDock(palDiagram, Dock.Left);
            pnlMain.Children.Add(pnlTop);
            pnlMain.Children.Add(lblStatus);
            pnlMain.Children.Add(palDiagram);
            pnlMain.Children.Add(vwDiagram);
            Content = pnlMain;
            if (palDiagram.Items.Count == 0)
                palDiagram.LoadDefaultItems();
            // a click on a palette item arms the shape tool of the view, a drag
            // drops the shape where the mouse is released
            palDiagram.View = vwDiagram;

            FEditor.BuildSample();
            FUpdating = true;
            cbTool.SelectedIndex = TFlowchartEditor.CS_TOOL_SELECT;
            cbKind.SelectedIndex = TFlowchartEditor.CS_KIND_ORTHOGONAL;
            cbTheme.SelectedIndex = TFlowchartEditor.CS_THEME_LIGHT;
            FUpdating = false;
            FEditor.ApplyTheme(TFlowchartEditor.CS_THEME_LIGHT);

            btnOpen.Click += (s, e) =>
            {
                string vFile = DoAskFile(false, "Diagram (*.json)|*.json", null);
                if (vFile != null)
                    FEditor.OpenJSON(vFile);
            };
            btnSave.Click += (s, e) =>
            {
                string vFile = DoAskFile(true, "Diagram (*.json)|*.json", "flowchart.json");
                if (vFile != null)
                    FEditor.SaveJSON(vFile);
            };
            btnPNG.Click += (s, e) =>
            {
                string vFile = DoAskFile(true, "PNG image (*.png)|*.png", "flowchart.png");
                if (vFile != null)
                    vwDiagram.SaveToPNG(vFile);
            };
            btnSVG.Click += (s, e) =>
            {
                string vFile = DoAskFile(true, "SVG image (*.svg)|*.svg", "flowchart.svg");
                if (vFile != null)
                    vwDiagram.SaveToSVG(vFile);
            };
            btnUndo.Click += (s, e) => vwDiagram.Undo();
            btnRedo.Click += (s, e) => vwDiagram.Redo();
            btnLayout.Click += (s, e) => FEditor.Layout();
            btnZoomOut.Click += (s, e) => FEditor.ZoomOut();
            btnZoomIn.Click += (s, e) => FEditor.ZoomIn();
            btnFit.Click += (s, e) => vwDiagram.ZoomToFit();
            cbTool.SelectionChanged += (s, e) =>
            {
                if (FUpdating)
                    return;
                FEditor.SetTool(cbTool.SelectedIndex);
                vwDiagram.Focus();
            };
            cbKind.SelectionChanged += (s, e) =>
            {
                if (!FUpdating)
                    FEditor.SetKind(cbKind.SelectedIndex);
            };
            cbTheme.SelectionChanged += (s, e) =>
            {
                if (!FUpdating)
                    FEditor.ApplyTheme(cbTheme.SelectedIndex);
            };
            chkReadOnly.Checked += (s, e) => FEditor.SetReadOnly(true);
            chkReadOnly.Unchecked += (s, e) => FEditor.SetReadOnly(false);
            palDiagram.OnItemClick += (s, aItem) => FEditor.UpdateStatus();
            vwDiagram.OnChange += (s, aChanges) => FEditor.UpdateStatus();
            vwDiagram.OnSelectionChange += (s) => FEditor.UpdateStatus();
            vwDiagram.OnZoomChange += (s) => FEditor.UpdateStatus();
            FEditor.UpdateStatus();

            ContentRendered += (s, e) => Dispatcher.BeginInvoke(DispatcherPriority.ApplicationIdle, new Action(DoShown));
            if ((FTestFile != null) || (FSnapshotFile != null))
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Left = -32000;
                Top = -32000;
                ShowInTaskbar = false;
                // the self test drives view.Controller; the real mouse must not reach
                // the view: CaptureMouse (a press through the controller) makes WPF
                // raise a MouseMove at the real cursor, which from a window at -32000
                // is about 32000 pixels away and would drag the pressed node there
                PreviewMouseMove += (s, e) => e.Handled = true;
                PreviewMouseDown += (s, e) => e.Handled = true;
                PreviewMouseUp += (s, e) => e.Handled = true;
                PreviewMouseWheel += (s, e) => e.Handled = true;
            }
            else
                WindowStartupLocation = WindowStartupLocation.CenterScreen;
        }
```
