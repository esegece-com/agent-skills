# TsgcPDFTextExtractor - Example

From the shipped demo `PDF\MigrateFromPdfiumViewer\MainForm.cs`, trimmed to the parts that touch
`TsgcPDFTextExtractor`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.Drawing.Imaging;
using System.Drawing.Printing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcPDF;

        internal string ExtractText(int APageIndex)
        {
            // PdfiumViewer: PdfDocument.GetPdfText(page) returns the plain text of a page.
            // sgcPDF: TsgcPDFDocument.ExtractTextW(page) is the same plain text, and
            // TsgcPDFViewerControl.PageText(page) returns a TsgcPDFTextExtractor with the
            // characters and their positions (GetTextWithPositions); the user can also select
            // text with the mouse and copy it (SelectedText, CopyToClipboard)
            string vText = FViewer.Document.ExtractTextW(APageIndex);
            Log("Text of page " + sgcPDF_RTL.IntToStr(APageIndex + 1) + ": " + vText.Trim());
            TsgcPDFTextExtractor vExtractor = FViewer.PageText(APageIndex);
            if (vExtractor != null)
                Log("Characters with positions: " + sgcPDF_RTL.IntToStr(vExtractor.GetCharCount()));
            return vText;
        }
```
