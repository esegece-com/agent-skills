# TsgcPDFSignaturePad - Example

From the shipped demo `PDF\SignaturePad\MainForm.cs`, trimmed to the parts that touch
`TsgcPDFSignaturePad`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcPDF;

        private TsgcPDFSignaturePad pad;
        private void BuildControls()
        {
            Text = "sgcPDF - Signature Pad Demo";
            Font = new Font("Segoe UI", 9F);
            ClientSize = new Size(920, 540);
            MinimumSize = new Size(640, 360);
            StartPosition = FormStartPosition.CenterScreen;

            // the pad first, so the docked bars added after it take their edges first
            pad = new TsgcPDFSignaturePad();
            pad.Dock = DockStyle.Fill;
            pad.BorderStyle = BorderStyle.FixedSingle;
            pad.OnChange = PadChange;
            Panel pnlPad = new Panel();
            pnlPad.Dock = DockStyle.Fill;
            pnlPad.Padding = new Padding(12);
            pnlPad.Controls.Add(pad);
            Controls.Add(pnlPad);

            pnlTools = new FlowLayoutPanel();
            pnlTools.Dock = DockStyle.Top;
            pnlTools.AutoSize = true;
            pnlTools.Padding = new Padding(8, 6, 8, 2);
            pnlTools.WrapContents = true;

            AddLabel(pnlTools, "Pen colour:");
            cboColor = new ComboBox();
            cboColor.DropDownStyle = ComboBoxStyle.DropDownList;
            cboColor.Width = 100;
            cboColor.Items.AddRange(CPenColorNames);
            cboColor.SelectedIndex = 0;
            cboColor.SelectedIndexChanged += cboColorChange;
            pnlTools.Controls.Add(cboColor);

            AddLabel(pnlTools, "Width:");
            edtWidth = new NumericUpDown();
            edtWidth.Width = 56;
            edtWidth.DecimalPlaces = 1;
            edtWidth.Increment = 0.5M;
            edtWidth.Minimum = 0.5M;
            edtWidth.Maximum = 12M;
            edtWidth.Value = (decimal)pad.PenWidth;
            edtWidth.ValueChanged += edtWidthChange;
            pnlTools.Controls.Add(edtWidth);

            chkPressure = AddCheck(pnlTools, "Pressure", pad.PressureSensitive);
            chkPressure.CheckedChanged += chkPressureChange;
            chkVelocity = AddCheck(pnlTools, "Velocity", pad.VelocitySensitive);
            chkVelocity.CheckedChanged += chkVelocityChange;

            btnClear = AddButton(pnlTools, "Clear", btnClearClick);
            btnUndo = AddButton(pnlTools, "Undo", btnUndoClick);
            btnRedo = AddButton(pnlTools, "Redo", btnRedoClick);
            btnSavePNG = AddButton(pnlTools, "Save PNG...", btnSavePNGClick);
            btnSaveSVG = AddButton(pnlTools, "Save SVG...", btnSaveSVGClick);
            Controls.Add(pnlTools);

            pnlSign = new FlowLayoutPanel();
            pnlSign.Dock = DockStyle.Bottom;
            pnlSign.AutoSize = true;
            pnlSign.Padding = new Padding(8, 2, 8, 6);

            AddLabel(pnlSign, "Certificate (PFX):");
            edtPFX = new TextBox();
            edtPFX.Width = 220;
            pnlSign.Controls.Add(edtPFX);
            btnPFX = AddButton(pnlSign, "...", btnPFXClick);
            btnPFX.Width = 30;
            AddLabel(pnlSign, "Password:");
            edtPassword = new TextBox();
            edtPassword.Width = 100;
            edtPassword.UseSystemPasswordChar = true;
            pnlSign.Controls.Add(edtPassword);
            AddLabel(pnlSign, "Reason:");
            edtReason = new TextBox();
            edtReason.Width = 140;
            edtReason.Text = "Document approval";
            pnlSign.Controls.Add(edtReason);
            btnSign = AddButton(pnlSign, "Sign PDF...", btnSignClick);
            btnSign.Width = 90;
            Controls.Add(pnlSign);

            stbStatus = new StatusStrip();
            lblInk = new ToolStripStatusLabel();
            lblInk.AutoSize = false;
            lblInk.Width = 230;
            lblInk.TextAlign = ContentAlignment.MiddleLeft;
            lblMessage = new ToolStripStatusLabel();
            lblMessage.Spring = true;
            lblMessage.TextAlign = ContentAlignment.MiddleLeft;
            lblMessage.Text = "Draw your signature with the mouse, a finger or a pen.";
            stbStatus.Items.Add(lblInk);
            stbStatus.Items.Add(lblMessage);
            Controls.Add(stbStatus);

            dlgOpen = new OpenFileDialog();
            dlgSave = new SaveFileDialog();
        }

        private static void DrawSample(TsgcPDFSignaturePadModel AModel, double AWidth, double AHeight)
        {
            uint vTime = (uint)Environment.TickCount;
            const int CPoints = 120;
            for (int i = 0; i <= CPoints; i++)
            {
                double t = (double)i / CPoints;
                double x = AWidth * (0.12 + 0.62 * t) + AWidth * 0.04 * Math.Cos(t * 6 * Math.PI);
                double y = AHeight * (0.48 - 0.16 * Math.Sin(t * 6 * Math.PI) * (1 - 0.4 * t));
                double p = 0.45 + 0.45 * Math.Sin(t * Math.PI);
                if (i == 0)
                    AModel.BeginStroke(x, y, p, vTime);
                else
                    AModel.AddPoint(x, y, p, vTime);
                vTime += 8;
            }
            AModel.EndStroke();
            vTime += 200;
            AModel.BeginStroke(AWidth * 0.16, AHeight * 0.74, 0.6, vTime);
            for (int i = 1; i <= 30; i++)
            {
                vTime += 10;
                AModel.AddPoint(AWidth * (0.16 + 0.66 * i / 30.0), AHeight * (0.74 - 0.03 * i / 30.0),
                    0.6 + 0.3 * Math.Sin(i * Math.PI / 30.0), vTime);
            }
            AModel.EndStroke();
        }
```
