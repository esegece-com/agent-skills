# TsgcWinFormsDiagramMinimap - Example

From the shipped demo `Diagram\DiagramStudio\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsDiagramMinimap`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Text;
using System.Threading;
using System.Threading.Tasks;
using System.Windows.Forms;
using esegece.sgcDiagram;
using esegece.sgcUICore;

        private readonly TsgcWinFormsDiagramMinimap mmDiagram;
        public TFRMDiagramStudio(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcDiagram DiagramStudio (Windows Forms)";
            AutoScaleMode = AutoScaleMode.Dpi;
            AutoScaleDimensions = new SizeF(96F, 96F);
            ClientSize = new Size(1280, 800);
            Font = new Font("Segoe UI", 9F);

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 40 };
            int vLeft = 8;
            cbSample = new ComboBox { DropDownStyle = ComboBoxStyle.DropDownList, Location = new Point(vLeft, 8), Width = 130 };
            cbSample.Items.AddRange(CS_SAMPLES);
            pnlTop.Controls.Add(cbSample);
            vLeft += 134;
            Button btnImport = DoButton("Import...", ref vLeft, 76);
            Button btnPNG = DoButton("Export PNG...", ref vLeft, 92);
            Button btnSVG = DoButton("Export SVG...", ref vLeft, 92);
            Button btnPDF = DoButton("Export PDF...", ref vLeft, 92);
            btnUndo = DoButton("Undo", ref vLeft, 56);
            btnRedo = DoButton("Redo", ref vLeft, 56);
            Button btnZoomOut = DoButton("-", ref vLeft, 28);
            lblZoom = new Label { Location = new Point(vLeft, 12), Width = 48, TextAlign = ContentAlignment.TopCenter };
            pnlTop.Controls.Add(lblZoom);
            vLeft += 52;
            Button btnZoomIn = DoButton("+", ref vLeft, 28);
            Button btnFit = DoButton("Fit", ref vLeft, 44);
            chkRulers = DoCheckBox("Rulers", ref vLeft);
            chkMinimap = DoCheckBox("Minimap", ref vLeft);

            lblStatus = new Label { Dock = DockStyle.Bottom, Height = 24, TextAlign = ContentAlignment.MiddleLeft };
            palDiagram = new TsgcWinFormsDiagramPalette { Dock = DockStyle.Left, Width = 200 };
            vwDiagram = new TsgcWinFormsDiagramView { Dock = DockStyle.Fill, ShowRulers = true };
            mmDiagram = new TsgcWinFormsDiagramMinimap { Dock = DockStyle.Right, Width = 220 };
            // docking runs from the last control added to the first
            Controls.Add(vwDiagram);
            Controls.Add(mmDiagram);
            Controls.Add(palDiagram);
            Controls.Add(pnlTop);
            Controls.Add(lblStatus);

            // six stencil libraries, filtered by the search box on top
            palDiagram.Libraries = CS_LIBRARIES;
            palDiagram.ShowSearch = true;
            palDiagram.View = vwDiagram;
            mmDiagram.View = vwDiagram;
            vwDiagram.MindMap.Layout.LevelGap = 70;
            vwDiagram.MindMap.Layout.SiblingGap = 14;

            // the live status of the network sample: the device key is the node Data
            stbNetwork = new TsgcDiagramStatusBinding
            {
                SynchronizationContext = SynchronizationContext.Current,
                KeySource = TsgcDiagramStatusKeySource.dskData,
                View = vwDiagram
            };
            DoBuildRules();
            tmrFeed = new System.Windows.Forms.Timer { Interval = 1000 };
            tmrFeed.Tick += (s, e) => DoFeed();

            PDFExporterRegister();
            btnPDF.Enabled = TsgcUIPrint.PDFExportAvailable;

            cbSample.SelectedIndex = CS_SAMPLE_FLOWCHART;
            DoLoadSample(CS_SAMPLE_FLOWCHART);
            cbSample.SelectionChangeCommitted += (s, e) => DoLoadSample(cbSample.SelectedIndex);
            btnImport.Click += (s, e) =>
            {
                using (OpenFileDialog oDialog = new OpenFileDialog
                {
                    Filter = "Diagrams (*.drawio;*.xml;*.graphml;*.vsdx;*.mmd;*.mermaid)|*.drawio;*.xml;*.graphml;*.vsdx;*.mmd;*.mermaid|All files (*.*)|*.*"
                })
                    if (oDialog.ShowDialog(this) == DialogResult.OK)
                        ImportFile(oDialog.FileName);
            };
            btnPNG.Click += (s, e) => DoAskExport("PNG image (*.png)|*.png", "diagram.png", 0);
            btnSVG.Click += (s, e) => DoAskExport("SVG image (*.svg)|*.svg", "diagram.svg", 1);
            btnPDF.Click += (s, e) => DoAskExport("PDF document (*.pdf)|*.pdf", "diagram.pdf", 2);
            btnUndo.Click += (s, e) => vwDiagram.Undo();
            btnRedo.Click += (s, e) => vwDiagram.Redo();
            btnZoomOut.Click += (s, e) => vwDiagram.Zoom = vwDiagram.Zoom / 1.25;
            btnZoomIn.Click += (s, e) => vwDiagram.Zoom = vwDiagram.Zoom * 1.25;
            btnFit.Click += (s, e) => vwDiagram.ZoomToFit();
            chkRulers.CheckedChanged += (s, e) => vwDiagram.ShowRulers = chkRulers.Checked;
            chkMinimap.CheckedChanged += (s, e) => mmDiagram.Visible = chkMinimap.Checked;
            vwDiagram.OnChange += (s, aChanges) => DoUpdateState();
            vwDiagram.OnSelectionChange += (s) => DoUpdateState();
            vwDiagram.OnZoomChange += (s) => DoUpdateState();
            FormClosed += (s, e) =>
            {
                tmrFeed.Stop();
                stbNetwork.Dispose();
            };
            DoUpdateState();

            Shown += (s, e) => BeginInvoke(new Action(DoShown));
            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
            }
            else
                StartPosition = FormStartPosition.CenterScreen;
        }
```
