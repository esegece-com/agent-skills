# TsgcAvaloniaDiagramPalette - Example

From the shipped demo `Diagram\FlowchartAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaDiagramPalette`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Interactivity;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Platform.Storage;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcDiagram;
using esegece.sgcUICore;
using FlowchartDemo;

        private readonly TsgcAvaloniaDiagramPalette palDiagram;
        public TFRMFlowchartAvalonia(string aTestFile, string aSnapshotFile)
        {
            FTestFile = aTestFile;
            FSnapshotFile = aSnapshotFile;
            Title = "sgcDiagram FlowchartEditor (Avalonia)";
            Width = 1240;
            Height = 800;
            FEditor = new TFlowchartEditor(this);

            pnlTop = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(8) };
            Button btnOpen = DoButton("Open...");
            Button btnSave = DoButton("Save...");
            Button btnPNG = DoButton("Export PNG...");
            Button btnSVG = DoButton("Export SVG...");
            btnUndo = DoButton("Undo");
            btnRedo = DoButton("Redo");
            cbTool = DoCombo(TFlowchartEditor.CS_TOOLS, 110);
            btnZoomOut = DoButton("-");
            lblZoom = new TextBlock { Width = 48, TextAlignment = TextAlignment.Center, VerticalAlignment = VerticalAlignment.Center };
            pnlTop.Children.Add(lblZoom);
            btnZoomIn = DoButton("+");
            btnFit = DoButton("Fit");
            cbKind = DoCombo(TFlowchartEditor.CS_KINDS, 120);
            btnLayout = DoButton("Layered layout");
            btnLayout.IsVisible = TFlowchartEditor.CS_LAYOUT_AVAILABLE;
            cbTheme = DoCombo(TFlowchartEditor.CS_THEMES, 90);
            chkReadOnly = new CheckBox { Content = "Read only", VerticalAlignment = VerticalAlignment.Center,
                Margin = new Thickness(4, 0, 0, 0) };
            pnlTop.Children.Add(chkReadOnly);

            lblStatus = new TextBlock { Margin = new Thickness(8, 4, 8, 4) };
            palDiagram = new TsgcAvaloniaDiagramPalette { Width = 170 };
            vwDiagram = new TsgcAvaloniaDiagramView();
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
            // drops the shape where the pointer is released
            palDiagram.View = vwDiagram;

            FEditor.BuildSample();
            FUpdating = true;
            cbTool.SelectedIndex = TFlowchartEditor.CS_TOOL_SELECT;
            cbKind.SelectedIndex = TFlowchartEditor.CS_KIND_ORTHOGONAL;
            cbTheme.SelectedIndex = TFlowchartEditor.CS_THEME_LIGHT;
            FUpdating = false;
            FEditor.ApplyTheme(TFlowchartEditor.CS_THEME_LIGHT);

            btnOpen.Click += async (s, e) =>
            {
                string vFile = await DoAskFile(false, "Diagram", "*.json", null);
                if (vFile != null)
                    FEditor.OpenJSON(vFile);
            };
            btnSave.Click += async (s, e) =>
            {
                string vFile = await DoAskFile(true, "Diagram", "*.json", "flowchart.json");
                if (vFile != null)
                    FEditor.SaveJSON(vFile);
            };
            btnPNG.Click += async (s, e) =>
            {
                string vFile = await DoAskFile(true, "PNG image", "*.png", "flowchart.png");
                if (vFile != null)
                    vwDiagram.SaveToPNG(vFile);
            };
            btnSVG.Click += async (s, e) =>
            {
                string vFile = await DoAskFile(true, "SVG image", "*.svg", "flowchart.svg");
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
                if (FUpdating || (cbTool.SelectedIndex < 0))
                    return;
                FEditor.SetTool(cbTool.SelectedIndex);
                vwDiagram.Focus();
            };
            cbKind.SelectionChanged += (s, e) =>
            {
                if (!FUpdating && (cbKind.SelectedIndex >= 0))
                    FEditor.SetKind(cbKind.SelectedIndex);
            };
            cbTheme.SelectionChanged += (s, e) =>
            {
                if (!FUpdating && (cbTheme.SelectedIndex >= 0))
                    FEditor.ApplyTheme(cbTheme.SelectedIndex);
            };
            chkReadOnly.IsCheckedChanged += (s, e) => FEditor.SetReadOnly(chkReadOnly.IsChecked == true);
            palDiagram.OnItemClick = (s, aItem) => FEditor.UpdateStatus();
            vwDiagram.OnChange = (s, aChanges) => FEditor.UpdateStatus();
            vwDiagram.OnSelectionChange = (s) => FEditor.UpdateStatus();
            vwDiagram.OnZoomChange = (s) => FEditor.UpdateStatus();
            FEditor.UpdateStatus();

            Opened += (s, e) => Dispatcher.UIThread.Post(DoShown, DispatcherPriority.Background);
            if ((FTestFile != null) || (FSnapshotFile != null))
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Position = new PixelPoint(-32000, -32000);
                ShowInTaskbar = false;
            }
            else
                WindowStartupLocation = WindowStartupLocation.CenterScreen;
        }
```
