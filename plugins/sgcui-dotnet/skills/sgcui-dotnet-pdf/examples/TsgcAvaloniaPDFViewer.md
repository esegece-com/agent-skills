# TsgcAvaloniaPDFViewer - Example

From the shipped demo `Suite\AvaloniaProAlternative\ViewModels\TOverlapViewModels.cs`, trimmed to the parts that touch
`TsgcAvaloniaPDFViewer`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.ObjectModel;
using System.IO;
using Avalonia;
using Avalonia.Styling;
using esegece.sgcPDF;
using esegece.sgcUICore;

        private static TsgcPDFDocument DoBuild()
        {
            byte[] vBytes;
            using (TsgcPDFDocument oWriter = new TsgcPDFDocument())
            {
                for (int i = 1; i <= CS_PAGES; i++)
                {
                    TsgcPDFPage oPage = oWriter.AddPage(595, 842);
                    oPage.DrawRectangleFill(0, 772, 595, 70, 0.12, 0.23, 0.54);
                    oPage.DrawTextColor("Quarterly report, page " + i + " of " + CS_PAGES, 50, 800,
                        TsgcPDFStandardFont.sfHelveticaBold, 20, 1, 1, 1);
                    oPage.DrawText("Built in code with sgcPDF (TsgcPDFDocument) and shown by TsgcAvaloniaPDFViewer.", 50,
                        730, TsgcPDFStandardFont.sfHelvetica, 12);
                    oPage.DrawText("Search, zoom, thumbnails and text selection work on it like on any PDF file.", 50,
                        710, TsgcPDFStandardFont.sfHelvetica, 12);
                    for (int k = 0; k < 6; k++)
                        oPage.DrawRectangleFill(60 + k * 80, 420, 50, 40 + ((i * 3 + k * 5) % 9) * 25, 0.15, 0.39, 0.92);
                    oPage.DrawRectangle(40, 40, 515, 712, 1.0);
                }
                using (MemoryStream oStream = new MemoryStream())
                {
                    oWriter.SaveToStream(oStream);
                    vBytes = oStream.ToArray();
                }
            }
            TsgcPDFDocument vResult = new TsgcPDFDocument();
            vResult.LoadFromBytes(vBytes);
            return vResult;
        }
```
