# TsgcPDFRedactor - Example

From the shipped demo `PDF\PDFRedaction\MainForm.cs`, trimmed to the parts that touch
`TsgcPDFRedactor`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcPDF;

        private void Redact(string aFileName)
        {
            TsgcPDFRedactor oRedactor = new TsgcPDFRedactor();
            // redact every occurrence of a text, on all the pages
            if (edtSearch.Text != "")
                oRedactor.AddText(edtSearch.Text, chkCase.Checked, chkWholeWord.Checked);
            // redact an area given in PDF coordinates
            if (sgcPDF_RTL.Trim(edtArea.Text) != "")
            {
                // .NET: TStringList.CommaText
                string[] oParts = edtArea.Text.Split(',');
                if (oParts.Length != 5)
                    throw new Exception("The area needs 5 values: page, left, bottom, " +
                        "right, top");
                oRedactor.AddArea(sgcPDF_RTL.StrToInt(oParts[0].Trim()), StrToFloat(oParts[1]),
                    StrToFloat(oParts[2]), StrToFloat(oParts[3]), StrToFloat(oParts[4]));
            }
            // options: fill color, overlay text and metadata removal
            TsgcPDFRedactionOptions vOptions = oRedactor.Options;
            switch (cboColor.SelectedIndex)
            {
                case 1:
                    vOptions.FillColorR = 1;
                    vOptions.FillColorG = 1;
                    vOptions.FillColorB = 1;
                    break;
                case 2:
                    vOptions.FillColorR = 0.8;
                    vOptions.FillColorG = 0;
                    vOptions.FillColorB = 0;
                    break;
                default:
                    vOptions.FillColorR = 0;
                    vOptions.FillColorG = 0;
                    vOptions.FillColorB = 0;
                    break;
            }
            vOptions.OverlayText = edtOverlay.Text;
            vOptions.OverlayFontSize = 8;
            vOptions.RemoveMetadata = chkMetadata.Checked;
            oRedactor.Options = vOptions;
            // removes the content under the areas and writes a new file
            oRedactor.Apply(FInputFile, aFileName);
            Log("Redacted PDF saved to " + aFileName);
            Log(sgcPDF_RTL.Format("  text matches %d, removed glyphs %d, removed paths %d, " +
                "redacted images %d, removed annotations %d", oRedactor.TextMatches,
                oRedactor.RemovedGlyphs, oRedactor.RemovedPaths, oRedactor.RedactedImages,
                oRedactor.RemovedAnnotations));
            TsgcStringList vLog = oRedactor.GetLog();
            for (int i = 0; i < vLog.Count; i++)
                Log("  " + vLog[i]);
        }
```
