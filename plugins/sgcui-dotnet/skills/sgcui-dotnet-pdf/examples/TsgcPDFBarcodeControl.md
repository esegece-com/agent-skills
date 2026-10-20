# TsgcPDFBarcodeControl - Example

From the shipped demo `PDF\PDFBarcodeControl\MainForm.cs`, trimmed to the parts that touch
`TsgcPDFBarcodeControl`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.IO;
using System.Text;
using System.Windows.Forms;
using esegece.sgcPDF;

        private TsgcPDFBarcodeControl[] FBarcodes = new TsgcPDFBarcodeControl[CS_COUNT];
        private void DoCreateCells()
        {
            for (int i = 0; i < CS_COUNT; i++)
            {
                TsgcPDFBarcodeType vType = (TsgcPDFBarcodeType)i;
                Panel oCell = new Panel();
                oCell.Padding = new Padding(4);
                oCell.BackColor = SystemColors.Control;
                FCells[i] = oCell;
                // the barcode fills the cell between the symbology name above it and its status below it
                TsgcPDFBarcodeControl oBarcode = new TsgcPDFBarcodeControl();
                oBarcode.Dock = DockStyle.Fill;
                oBarcode.Symbology = vType;
                oBarcode.Tag = i;
                oBarcode.Cursor = Cursors.Hand;
                oBarcode.Click += DoBarcodeClick;
                oBarcode.OnError = DoBarcodeError;
                oCell.Controls.Add(oBarcode);
                FBarcodes[i] = oBarcode;
                Label oStatus = new Label();
                oStatus.Dock = DockStyle.Bottom;
                oStatus.Height = 18;
                oStatus.AutoEllipsis = true;
                oStatus.UseMnemonic = false;
                oCell.Controls.Add(oStatus);
                FStatus[i] = oStatus;
                Label oName = new Label();
                oName.Dock = DockStyle.Top;
                oName.Height = 18;
                oName.Text = CS_NAMES[i];
                oName.Font = new Font(Font, FontStyle.Bold);
                oCell.Controls.Add(oName);
                pnlGrid.Controls.Add(oCell);
            }
        }

        private void DoDrawSymbol(TsgcPDFPage APage, TsgcPDFBarcodeControl AControl, double ALeft, double ABottom,
            double AWidth, double AHeight)
        {
            // the symbol of the control draws itself: the same modules, rotation, quiet zone, bar height and text
            // line as the control, fitted in the cell
            AControl.Symbol.DrawToPDF(APage, ALeft, ABottom, AWidth, AHeight, DoColorToRGB(AControl.BarColor),
                DoColorToRGB(AControl.BackColor), TsgcPDFStandardFont.sfHelvetica);
        }

        private void DoRunTest(string AFolder)
        {
            string vFile, vData;
            bool vPassed, vRaised;
            // 1. one control per symbology, every sample text encodes
            for (int i = 0; i < CS_COUNT; i++)
            {
                DoCheck(CS_NAMES[i] + ": the control has its symbology", FBarcodes[i].Symbology == (TsgcPDFBarcodeType)i);
                DoCheck(CS_NAMES[i] + ": the sample text encodes", FBarcodes[i].IsValid());
            }
            // 2. Save PNG and Save SVG of every symbology
            for (int i = 0; i < CS_COUNT; i++)
            {
                DoSelect((TsgcPDFBarcodeType)i);
                vFile = AFolder + CS_FILES[i] + ".png";
                File.Delete(vFile);
                DoSaveSelected(false, vFile);
                vData = DoLoadFile(vFile);
                DoCheck(CS_NAMES[i] + ": Save PNG writes a PNG file", DoIsPNG(vData));
                DoCheck(CS_NAMES[i] + ": the PNG has Module size pixels per module", DoIsPNG(vData) &&
                    (DoPNGValue(vData, 16) == FBarcodes[i].Symbol.ModuleWidth * DoModuleSize()) &&
                    (DoPNGValue(vData, 20) == FBarcodes[i].Symbol.ModuleHeight * DoModuleSize()));
                vFile = AFolder + CS_FILES[i] + ".svg";
                File.Delete(vFile);
                DoSaveSelected(true, vFile);
                vData = DoLoadFile(vFile);
                DoCheck(CS_NAMES[i] + ": Save SVG writes an SVG file", vData.Contains("<svg") &&
                    vData.Contains("</svg>"));
            }
            // 3. the text edit is bound to every control
            FErrorCount = 0;
            edtText.Text = "12345670";
            vPassed = true;
            for (int i = 0; i < CS_COUNT; i++)
                if (FBarcodes[i].Text != "12345670")
                    vPassed = false;
            DoCheck("the text edit sets the text of every control", vPassed);
            DoCheck("EAN-8 encodes 12345670", FBarcodes[(int)TsgcPDFBarcodeType.bcEAN8].IsValid());
            TsgcPDFBarcodeControl vEAN13 = FBarcodes[(int)TsgcPDFBarcodeType.bcEAN13];
            DoCheck("EAN-13 rejects 12345670", !vEAN13.IsValid() && (vEAN13.Symbol.LastError != ""));
            // 4. painting the invalid symbol fires OnError, which fills the status
            using (Bitmap oBitmap = new Bitmap(200, 100))
            using (Graphics oGraphics = Graphics.FromImage(oBitmap))
                vEAN13.PaintTo(oGraphics, new Rectangle(0, 0, 200, 100));
            DoCheck("OnError fires for the invalid EAN-13", FErrorCount > 0);
            DoCheck("the EAN-13 status shows the error",
                FStatus[(int)TsgcPDFBarcodeType.bcEAN13].Text == vEAN13.Symbol.LastError);
            // 5. an invalid text raises on export before any file is created
            DoSelect(TsgcPDFBarcodeType.bcEAN13);
            vFile = AFolder + "invalid.png";
            File.Delete(vFile);
            vRaised = false;
            try
            {
                DoSaveSelected(false, vFile);
            }
            catch (Exception)
            {
                vRaised = true;
            }
            DoCheck("Save PNG of an invalid text raises", vRaised);
            DoCheck("Save PNG of an invalid text creates no file", !File.Exists(vFile));
            // 6. the samples come back, rotation turns every control
            btnSamplesClick(null, EventArgs.Empty);
            DoCheck("an empty text gives the samples back", vEAN13.IsValid() &&
                (vEAN13.Text == CS_SAMPLES[(int)TsgcPDFBarcodeType.bcEAN13]));
            TsgcPDFBarcodeControl vCode128 = FBarcodes[(int)TsgcPDFBarcodeType.bcCode128];
            int vWidth = vCode128.Symbol.ModuleWidth;
            int vHeight = vCode128.Symbol.ModuleHeight;
            cboRotation.SelectedIndex = 1;
            vPassed = true;
            for (int i = 0; i < CS_COUNT; i++)
                if (FBarcodes[i].Rotation != TsgcPDFBarcodeRotation.br90)
                    vPassed = false;
            DoCheck("rotation 90 applies to every control", vPassed);
            DoCheck("rotation 90 swaps the size of Code 128", (vCode128.Symbol.ModuleWidth == vHeight) &&
                (vCode128.Symbol.ModuleHeight == vWidth));
            DoSelect(TsgcPDFBarcodeType.bcCode128);
            vFile = AFolder + "code128-90.png";
            File.Delete(vFile);
            DoSaveSelected(false, vFile);
            vData = DoLoadFile(vFile);
            DoCheck("the PNG of the turned Code 128 is taller than wide", DoIsPNG(vData) &&
                (DoPNGValue(vData, 20) > DoPNGValue(vData, 16)));
            // 7. fit and module size apply to every control
            cboFit.SelectedIndex = 1;
            edtModule.Value = 4;
            vPassed = true;
            for (int i = 0; i < CS_COUNT; i++)
                if ((FBarcodes[i].Fit != TsgcPDFBarcodeFit.bfModuleSize) || (FBarcodes[i].ModuleSize != 4))
                    vPassed = false;
            DoCheck("fit Module size, 4 pixels, applies to every control", vPassed);
            // 8. colours apply to every control and reach the exports
            Color vLightYellow = Color.FromArgb(0xFF, 0xFF, 0xE0);
            DoSetColors(Color.Navy, vLightYellow);
            vPassed = true;
            for (int i = 0; i < CS_COUNT; i++)
                if ((FBarcodes[i].BarColor.ToArgb() != Color.Navy.ToArgb()) ||
                    (FBarcodes[i].BackColor.ToArgb() != vLightYellow.ToArgb()))
                    vPassed = false;
            DoCheck("the colours apply to every control", vPassed);
            DoSelect(TsgcPDFBarcodeType.bcQRCode);
            vFile = AFolder + "qrcode-navy.svg";
            File.Delete(vFile);
            DoSaveS
// ... trimmed
```
