# TsgcWinFormsDiagramPalette - Example

From the shipped demo `Diagram\FlowchartEditor\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsDiagramPalette`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcDiagram;
using esegece.sgcUICore;
using FlowchartDemo;

        private readonly TsgcWinFormsDiagramPalette palDiagram;
        public TFRMFlowchartEditor(string aTestFile, string aSnapshotFile)
        {
            FTestFile = aTestFile;
            FSnapshotFile = aSnapshotFile;
            Text = "sgcDiagram FlowchartEditor (Windows Forms)";
            AutoScaleMode = AutoScaleMode.Dpi;
            AutoScaleDimensions = new SizeF(96F, 96F);
            ClientSize = new Size(1180, 760);
            Font = new Font("Segoe UI", 9F);
            FEditor = new TFlowchartEditor(this);

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 40 };
            int vLeft = 8;
            Button btnOpen = DoButton("Open...", ref vLeft, 70);
            Button btnSave = DoButton("Save...", ref vLeft, 70);
            Button btnPNG = DoButton("Export PNG...", ref vLeft, 90);
            Button btnSVG = DoButton("Export SVG...", ref vLeft, 90);
            btnUndo = DoButton("Undo", ref vLeft, 56);
            btnRedo = DoButton("Redo", ref vLeft, 56);
            cbTool = DoCombo(TFlowchartEditor.CS_TOOLS, ref vLeft, 96);
            btnZoomOut = DoButton("-", ref vLeft, 28);
            lblZoom = new Label { Location = new Point(vLeft, 12), Width = 44, TextAlign = ContentAlignment.TopCenter };
            pnlTop.Controls.Add(lblZoom);
            vLeft += 48;
            btnZoomIn = DoButton("+", ref vLeft, 28);
            btnFit = DoButton("Fit", ref vLeft, 44);
            cbKind = DoCombo(TFlowchartEditor.CS_KINDS, ref vLeft, 96);
            btnLayout = DoButton("Layered layout", ref vLeft, 104);
            btnLayout.Visible = TFlowchartEditor.CS_LAYOUT_AVAILABLE;
            cbTheme = DoCombo(TFlowchartEditor.CS_THEMES, ref vLeft, 70);
            chkReadOnly = new CheckBox { Text = "Read only", AutoSize = true, Location = new Point(vLeft + 4, 11) };
            pnlTop.Controls.Add(chkReadOnly);

            pnlStatus = new Panel { Dock = DockStyle.Bottom, Height = 24 };
            lblStatus = new Label { Dock = DockStyle.Fill, TextAlign = ContentAlignment.MiddleLeft };
            pnlStatus.Controls.Add(lblStatus);
            palDiagram = new TsgcWinFormsDiagramPalette { Dock = DockStyle.Left, Width = 170 };
            vwDiagram = new TsgcWinFormsDiagramView { Dock = DockStyle.Fill };
            // docking runs from the last control added to the first
            Controls.Add(vwDiagram);
            Controls.Add(palDiagram);
            Controls.Add(pnlTop);
            Controls.Add(pnlStatus);
            if (palDiagram.Items.Count == 0)
                palDiagram.LoadDefaultItems();
            // a click on a palette item arms the shape tool of the view, a drag
            // drops the shape where the mouse is released
            palDiagram.View = vwDiagram;

            FEditor.BuildSample();
            cbTool.SelectedIndex = TFlowchartEditor.CS_TOOL_SELECT;
            cbKind.SelectedIndex = TFlowchartEditor.CS_KIND_ORTHOGONAL;
            cbTheme.SelectedIndex = TFlowchartEditor.CS_THEME_LIGHT;
            FEditor.ApplyTheme(TFlowchartEditor.CS_THEME_LIGHT);

            btnOpen.Click += (s, e) =>
            {
                using (OpenFileDialog oDialog = new OpenFileDialog { Filter = "Diagram (*.json)|*.json" })
                    if (oDialog.ShowDialog(this) == DialogResult.OK)
                        FEditor.OpenJSON(oDialog.FileName);
            };
            btnSave.Click += (s, e) =>
            {
                using (SaveFileDialog oDialog = new SaveFileDialog { Filter = "Diagram (*.json)|*.json", FileName = "flowchart.json" })
                    if (oDialog.ShowDialog(this) == DialogResult.OK)
                        FEditor.SaveJSON(oDialog.FileName);
            };
            btnPNG.Click += (s, e) =>
            {
                using (SaveFileDialog oDialog = new SaveFileDialog { Filter = "PNG image (*.png)|*.png", FileName = "flowchart.png" })
                    if (oDialog.ShowDialog(this) == DialogResult.OK)
                        vwDiagram.SaveToPNG(oDialog.FileName);
            };
            btnSVG.Click += (s, e) =>
            {
                using (SaveFileDialog oDialog = new SaveFileDialog { Filter = "SVG image (*.svg)|*.svg", FileName = "flowchart.svg" })
                    if (oDialog.ShowDialog(this) == DialogResult.OK)
                        vwDiagram.SaveToSVG(oDialog.FileName);
            };
            btnUndo.Click += (s, e) => vwDiagram.Undo();
            btnRedo.Click += (s, e) => vwDiagram.Redo();
            btnLayout.Click += (s, e) => FEditor.Layout();
            btnZoomOut.Click += (s, e) => FEditor.ZoomOut();
            btnZoomIn.Click += (s, e) => FEditor.ZoomIn();
            btnFit.Click += (s, e) => vwDiagram.ZoomToFit();
            cbTool.SelectionChangeCommitted += (s, e) => { FEditor.SetTool(cbTool.SelectedIndex); vwDiagram.Focus(); };
            cbKind.SelectionChangeCommitted += (s, e) => FEditor.SetKind(cbKind.SelectedIndex);
            cbTheme.SelectionChangeCommitted += (s, e) => FEditor.ApplyTheme(cbTheme.SelectedIndex);
            chkReadOnly.CheckedChanged += (s, e) => FEditor.SetReadOnly(chkReadOnly.Checked);
            palDiagram.OnItemClick += (s, aItem) => FEditor.UpdateStatus();
            vwDiagram.OnChange += (s, aChanges) => FEditor.UpdateStatus();
            vwDiagram.OnSelectionChange += (s) => FEditor.UpdateStatus();
            vwDiagram.OnZoomChange += (s) => FEditor.UpdateStatus();
            FEditor.UpdateStatus();

            Shown += (s, e) => BeginInvoke(new Action(DoShown));
            if ((FTestFile != null) || (FSnapshotFile != null))
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
            }
            else
                StartPosition = FormStartPosition.CenterScreen;
        }
```
