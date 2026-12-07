# TsgcWpfPDFBarcodeControl - Example

From the shipped demo `PDF\BarcodeControlWpf\MainWindow.cs`, trimmed to the parts that touch
`TsgcWpfPDFBarcodeControl`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Media;
using esegece.sgcPDF;

        private readonly TsgcWpfPDFBarcodeControl[] FBarcodes = new TsgcWpfPDFBarcodeControl[CS_COUNT];
        private Border NewCell(int AIndex)
        {
            DockPanel vPanel = new DockPanel();
            TextBlock vName = new TextBlock();
            vName.Text = CS_NAMES[AIndex];
            vName.FontWeight = FontWeights.Bold;
            vName.Margin = new Thickness(0, 0, 0, 2);
            DockPanel.SetDock(vName, Dock.Top);
            vPanel.Children.Add(vName);
            TextBlock vStatus = new TextBlock();
            vStatus.TextTrimming = TextTrimming.CharacterEllipsis;
            vStatus.Margin = new Thickness(0, 2, 0, 0);
            DockPanel.SetDock(vStatus, Dock.Bottom);
            vPanel.Children.Add(vStatus);
            FStatus[AIndex] = vStatus;
            // the barcode fills the cell between the symbology name above it and its status below it
            TsgcWpfPDFBarcodeControl vBarcode = new TsgcWpfPDFBarcodeControl();
            vBarcode.Width = double.NaN;
            vBarcode.Height = double.NaN;
            vBarcode.Symbology = (TsgcPDFBarcodeType)AIndex;
            vBarcode.Tag = AIndex;
            vBarcode.Cursor = Cursors.Hand;
            vBarcode.MouseLeftButtonUp += delegate { DoSelect((TsgcPDFBarcodeType)AIndex); };
            vBarcode.OnError = DoBarcodeError;
            vPanel.Children.Add(vBarcode);
            FBarcodes[AIndex] = vBarcode;
            Border vCell = new Border();
            vCell.Padding = new Thickness(4);
            vCell.Margin = new Thickness(2);
            vCell.Background = CS_CELL;
            vCell.Child = vPanel;
            FCells[AIndex] = vCell;
            return vCell;
        }

        private void DoRunTest(string AFolder, List<string> AFailed)
        {
            string vFile, vData;
            bool vPassed, vRaised;
            // 1. one control per symbology, every sample text encodes
            for (int i = 0; i < CS_COUNT; i++)
            {
                DoCheck(AFailed, CS_NAMES[i] + ": the control has its symbology",
                    FBarcodes[i].Symbology == (TsgcPDFBarcodeType)i);
                DoCheck(AFailed, CS_NAMES[i] + ": the sample text encodes", FBarcodes[i].IsValid());
            }
            // 2. Save PNG and Save SVG of every symbology
            for (int i = 0; i < CS_COUNT; i++)
            {
                DoSelect((TsgcPDFBarcodeType)i);
                vFile = Path.Combine(AFolder, CS_FILES[i] + ".png");
                File.Delete(vFile);
                DoSaveSelected(false, vFile);
                vData = DoLoadFile(vFile);
                DoCheck(AFailed, CS_NAMES[i] + ": the PNG has Module size pixels per module", DoIsPNG(vData) &&
                    (DoPNGValue(vData, 16) == FBarcodes[i].Symbol.ModuleWidth * DoModuleSize()) &&
                    (DoPNGValue(vData, 20) == FBarcodes[i].Symbol.ModuleHeight * DoModuleSize()));
                vFile = Path.Combine(AFolder, CS_FILES[i] + ".svg");
                File.Delete(vFile);
                DoSaveSelected(true, vFile);
                vData = DoLoadFile(vFile);
                DoCheck(AFailed, CS_NAMES[i] + ": Save SVG writes an SVG file", vData.Contains("<svg") &&
                    vData.Contains("</svg>"));
            }
            // 3. the text box is bound to every control
            FErrorCount = 0;
            edtText.Text = "12345670";
            vPassed = true;
            for (int i = 0; i < CS_COUNT; i++)
                if (FBarcodes[i].Text != "12345670")
                    vPassed = false;
            DoCheck(AFailed, "the text box sets the text of every control", vPassed);
            DoCheck(AFailed, "EAN-8 encodes 12345670", FBarcodes[(int)TsgcPDFBarcodeType.bcEAN8].IsValid());
            TsgcWpfPDFBarcodeControl vEAN13 = FBarcodes[(int)TsgcPDFBarcodeType.bcEAN13];
            DoCheck(AFailed, "EAN-13 rejects 12345670", !vEAN13.IsValid() && (vEAN13.Symbol.LastError != ""));
            // 4. drawing the invalid symbol calls OnError, which fills the status
            UpdateLayout();
            DoCheck(AFailed, "OnError fires for the invalid EAN-13", FErrorCount > 0);
            DoCheck(AFailed, "the EAN-13 status shows the error",
                FStatus[(int)TsgcPDFBarcodeType.bcEAN13].Text == vEAN13.Symbol.LastError);
            // 5. an invalid text raises on export before any file is created
            DoSelect(TsgcPDFBarcodeType.bcEAN13);
            vFile = Path.Combine(AFolder, "invalid.png");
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
            DoCheck(AFailed, "Save PNG of an invalid text raises", vRaised);
            DoCheck(AFailed, "Save PNG of an invalid text creates no file", !File.Exists(vFile));
            // 6. the samples come back, rotation turns every control
            edtText.Text = "";
            DoCheck(AFailed, "an empty text gives the samples back", vEAN13.IsValid() &&
                (vEAN13.Text == CS_SAMPLES[(int)TsgcPDFBarcodeType.bcEAN13]));
            TsgcWpfPDFBarcodeControl vCode128 = FBarcodes[(int)TsgcPDFBarcodeType.bcCode128];
            int vWidth = vCode128.Symbol.ModuleWidth;
            int vHeight = vCode128.Symbol.ModuleHeight;
            cboRotation.SelectedIndex = 1;
            vPassed = true;
            for (int i = 0; i < CS_COUNT; i++)
                if (FBarcodes[i].Rotation != TsgcPDFBarcodeRotation.br90)
                    vPassed = false;
            DoCheck(AFailed, "rotation 90 applies to every control", vPassed);
            DoCheck(AFailed, "rotation 90 swaps the size of Code 128", (vCode128.Symbol.ModuleWidth == vHeight) &&
                (vCode128.Symbol.ModuleHeight == vWidth));
            DoSelect(TsgcPDFBarcodeType.bcCode128);
            vFile = Path.Combine(AFolder, "code128-90.png");
            File.Delete(vFile);
            DoSaveSelected(false, vFile);
            vData = DoLoadFile(vFile);
            DoCheck(AFailed, "the PNG of the turned Code 128 is taller than wide", DoIsPNG(vData) &&
                (DoPNGValue(vData, 20) > DoPNGValue(vData, 16)));
            // 7. fit and module size apply to every control
            cboFit.SelectedIndex = 1;
            cboModule.SelectedItem = "4";
            vPassed = true;
            for (int i = 0; i < CS_COUNT; i++)
                if ((FBarcodes[i].Fit != TsgcPDFBarcodeFit.bfModuleSize) || (FBarcodes[i].ModuleSize != 4))
                    vPassed = false;
            DoCheck(AFailed, "fit Module size, 4 pixels, applies to every control", vPassed);
            // 8. colours apply to every control and reach the exports
            cboBarColor.SelectedIndex = 1;
            cboBackColor.SelectedIndex = 1;
            vPassed = true;
            for (int i = 0; i < CS_COUNT; i++)
                if ((FBarcodes[i].BarColor != CS_BAR_COLORS[1]) || (FBarcodes[i].BackColor != CS_BACK_COLORS[1]))
                    vPassed = false;
            DoCheck(AFailed, "the colours apply to every control", vPassed);
            DoSelect(TsgcPDFBarcodeType.bcQRCode);
            vFile = Path.Combine(AFolder, "qrcode-navy.svg");
            File.Delete(vFile);
            DoSaveSelected(true, vFile);
            vData = DoLoadFile(vFile);
            DoCheck(AFailed, "the SVG draws the bars in navy", vData.Contains("#000080"));
            DoCheck(AFailed, "the SVG draws the background in light yellow", vData.Contains("#FFFFE0"));
            // 9. Add to PDF, every symbology turned and coloured, one of them invalid
            vFile = Path.Combine(AFolder, "barcodes.pdf");
            File.Delete(vFile);
            DoAddToPDF(vFile);
   
// ... trimmed
```
