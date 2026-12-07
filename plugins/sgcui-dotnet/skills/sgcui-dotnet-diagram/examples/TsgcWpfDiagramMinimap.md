# TsgcWpfDiagramMinimap - Example

From the shipped demo `Diagram\BPMNEditor\Program.cs`, trimmed to the parts that touch
`TsgcWpfDiagramMinimap`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Threading;
using Microsoft.Win32;
using esegece.sgcDiagram;

        private readonly TsgcWpfDiagramMinimap mmDiagram;
        public TFRMBPMNEditor(string aTestFile)
        {
            FTestFile = aTestFile;
            Title = "sgcDiagram BPMNEditor (WPF)";
            Width = 1280;
            Height = 820;

            pnlTop = new WrapPanel { Margin = new Thickness(8, 8, 8, 4) };
            DoButton("Import...", (s, e) =>
            {
                string vFile = DoAskFile(false, "Diagrams (*.drawio;*.xml;*.graphml;*.vsdx;*.mmd;*.mermaid)|*.drawio;*.xml;*.graphml;*.vsdx;*.mmd;*.mermaid", null);
                if (vFile != null)
                    ImportFile(vFile);
            });
            DoButton("Save JSON...", (s, e) =>
            {
                string vFile = DoAskFile(true, "Diagram (*.json)|*.json", "process.json");
                if (vFile != null)
                    vwDiagram.Diagram.SaveToFile(vFile);
            });
            DoButton("Export PNG...", (s, e) =>
            {
                string vFile = DoAskFile(true, "PNG image (*.png)|*.png", "process.png");
                if (vFile != null)
                    vwDiagram.SaveToPNG(vFile);
            });
            DoButton("Export SVG...", (s, e) =>
            {
                string vFile = DoAskFile(true, "SVG image (*.svg)|*.svg", "process.svg");
                if (vFile != null)
                    vwDiagram.SaveToSVG(vFile);
            });
            btnUndo = DoButton("Undo", (s, e) => vwDiagram.Undo());
            btnRedo = DoButton("Redo", (s, e) => vwDiagram.Redo());
            btnPool = DoButton("Add pool", (s, e) => DoAddPool());
            btnLane = DoButton("Add lane", (s, e) => DoAddLane());
            string[] vAlign = { "Align left", "Align center", "Align right", "Align top", "Align middle", "Align bottom" };
            for (int i = 0; i < vAlign.Length; i++)
            {
                int vIndex = i;
                btnAlign[i] = DoButton(vAlign[i], (s, e) => DoAlign(vIndex));
            }
            btnDistH = DoButton("Distribute horizontally", (s, e) => DoDistribute(true));
            btnDistV = DoButton("Distribute vertically", (s, e) => DoDistribute(false));
            btnMessage = DoButton("Message flow", (s, e) => vwDiagram.Controller.ApplyLineStyle(CS_MESSAGE_FLOW));
            DoButton("Fit", (s, e) => vwDiagram.ZoomToFit());

            lblStatus = new TextBlock { Margin = new Thickness(8, 4, 8, 4) };
            palDiagram = new TsgcWpfDiagramPalette { Width = 190 };
            vwDiagram = new TsgcWpfDiagramView();
            mmDiagram = new TsgcWpfDiagramMinimap { Width = 220, Height = 160, Margin = new Thickness(0, 0, 16, 16),
                HorizontalAlignment = HorizontalAlignment.Right, VerticalAlignment = VerticalAlignment.Bottom };
            // the minimap floats over the bottom right corner of the view
            Grid pnlView = new Grid();
            pnlView.Children.Add(vwDiagram);
            pnlView.Children.Add(mmDiagram);
            DockPanel pnlMain = new DockPanel();
            DockPanel.SetDock(pnlTop, Dock.Top);
            DockPanel.SetDock(lblStatus, Dock.Bottom);
            DockPanel.SetDock(palDiagram, Dock.Left);
            pnlMain.Children.Add(pnlTop);
            pnlMain.Children.Add(lblStatus);
            pnlMain.Children.Add(palDiagram);
            pnlMain.Children.Add(pnlView);
            Content = pnlMain;

            // only the BPMN library, with its search box
            palDiagram.Libraries = new[] { "bpmn" };
            palDiagram.ShowSearch = true;
            palDiagram.View = vwDiagram;
            mmDiagram.View = vwDiagram;

            DoBuildSample();
            vwDiagram.OnChange += (s, aChanges) => DoUpdateState();
            vwDiagram.OnSelectionChange += (s) => DoUpdateState();
            DoUpdateState();

            ContentRendered += (s, e) => Dispatcher.BeginInvoke(DispatcherPriority.ApplicationIdle, new Action(DoShown));
            if (FTestFile != null)
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Left = -32000;
                Top = -32000;
                ShowInTaskbar = false;
                // the self test drives the controller; the real mouse must not reach the view
                PreviewMouseMove += (s, e) => e.Handled = true;
                PreviewMouseDown += (s, e) => e.Handled = true;
                PreviewMouseUp += (s, e) => e.Handled = true;
                PreviewMouseWheel += (s, e) => e.Handled = true;
            }
            else
                WindowStartupLocation = WindowStartupLocation.CenterScreen;
        }
```
