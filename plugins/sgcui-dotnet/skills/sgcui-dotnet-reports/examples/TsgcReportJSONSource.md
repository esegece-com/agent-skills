# TsgcReportJSONSource - Example

From the shipped demo `Reports\MobileMAUI\DeliveryNoteReport.cs`, trimmed to the parts that touch
`TsgcReportJSONSource`. Open the demo for the whole program.

```csharp
using System;
using System.IO;
using esegece.sgcReports;

        private readonly TsgcReportJSONSource FLines;
        public DeliveryNoteReport(Func<Stream> aFallbackFont)
        {
            FFonts = new TsgcReportFontManager();
            FFonts.AddSystemFonts();
            // Resolve walks the fallback families (DejaVu Sans, Liberation Sans, Arial,
            // Noto Sans...); a standard face means no TrueType font was found
            if (FFonts.Resolve(CS_FONT, false, false).IsStandard && aFallbackFont != null)
            {
                using (Stream oStream = aFallbackFont())
                {
                    if (oStream != null)
                    {
                        MemoryStream oCopy = new MemoryStream();
                        oStream.CopyTo(oCopy);
                        oCopy.Position = 0;
                        FFonts.AddFontStream(CS_FONT, oCopy);
                    }
                }
            }

            FLines = new TsgcReportJSONSource();
            FLines.SourceName = "Lines";
            FLines.JSON = CS_LINES;

            FBuilder = new TsgcReportBuilder();
            FBuilder.Title("Delivery note").Units(TsgcReportUnits.ruMillimeters)
                // styles
                .Style("Base").Font(CS_FONT, 9).EndStyle()
                .Style("Title").Font(CS_FONT, 16).Bold().EndStyle()
                // A5 portrait, 128 mm wide between the margins
                .Page().Paper(TsgcReportPaperSize.rpsA5).Margins(10)
                // header: number, customer and a QR code with the number
                // Style before the first item sets the band style, after an item it styles that item
                .ReportTitle(34).Style("Base").Text("Delivery note [Number]", 0, 0, 100, 9).Style("Title")
                .TagRole(TsgcReportTagRole.rtrHeading1)
                .Text("Customer: [Customer]", 0, 12, 100, 6).Text("Date: [Date]", 0, 18, 100, 6)
                .Barcode(TsgcReportBarcodeSymbology.rbsQRCode, "[Number]", 104, 0, 24, 24)
                .AltText("QR code of the delivery note number").EndBand()
                // column captions
                .ColumnHeader(8).Style("Base").Bold().Text("Code", 0, 1, 25, 6)
                .Text("Description", 25, 1, 83, 6).Text("Qty", 108, 1, 20, 6).AlignRight().EndBand()
                // one line per delivered item
                .MasterData("Lines", 7).Style("Base").Text("[Lines.Code]", 0, 0, 25, 6)
                .Text("[Lines.Description]", 25, 0, 83, 6).Text("[Lines.Qty]", 108, 0, 20, 6)
                .AlignRight().EndBand()
                // total and a line for the signature
                .Summary(30).Style("Base").Line(0, 1, 128, 1)
                .Text("Total units [Sum(Lines.Qty)]", 68, 3, 60, 6).AlignRight().Bold()
                .Line(0, 24, 60, 24).Text("Received by", 0, 25, 60, 5).EndBand()
                .EndPage()
                // data, variables and fonts
                .Data(FLines).Variable("Number", "DN-2026-0142").Variable("Customer", "Blue Harbor Ltd")
                .Variable("Date", DateTime.Today.ToString("yyyy-MM-dd"))
                .FontManager(FFonts).Flush();
        }
```
