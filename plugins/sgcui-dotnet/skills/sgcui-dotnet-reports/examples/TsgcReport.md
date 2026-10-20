# TsgcReport - Example

From the shipped demo `Reports\ReportDesigner\InvoiceSample.cs`, trimmed to the parts that touch
`TsgcReport`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Globalization;
using System.IO;
using System.Text;
using esegece.sgcReports;
using TDesigner = esegece.sgcReports.TsgcWpfReportDesigner;
using TDesigner = esegece.sgcReports.TsgcAvaloniaReportDesigner;
using TDesigner = esegece.sgcReports.TsgcWinFormsReportDesigner;

        public readonly TsgcReport Report;
        public readonly TsgcReportEngine Engine;
        public readonly TsgcReportJSONSource Lines;
        public readonly TsgcReportJSONSource Sales;
        public readonly TsgcReportPDFExport PDF;
        public readonly TsgcReportDOCXExport DOCX;
        public readonly TsgcReportHTMLExport HTML;
        public TInvoiceSample()
        {
            Report = new TsgcReport();
            Engine = new TsgcReportEngine();
            Engine.Report = Report;
            Lines = new TsgcReportJSONSource();
            Lines.SourceName = "Lines";
            Sales = new TsgcReportJSONSource();
            Sales.SourceName = "Sales";
            CreateData();
            PDF = new TsgcReportPDFExport();
            PDF.Title = "Invoice " + CS_INVOICE;
            DOCX = new TsgcReportDOCXExport();
            HTML = new TsgcReportHTMLExport();
        }

        private static void AddStyle(TsgcReport aReport, string aName, double aSize, bool aBold,
            TsgcReportHAlign aHAlign = TsgcReportHAlign.rhaLeft)
        {
            TsgcReportStyle oStyle = aReport.Styles.Add();
            oStyle.Name = aName;
            oStyle.Font.Name = "Arial";
            oStyle.Font.Size = aSize;
            oStyle.Font.Bold = aBold;
            oStyle.HAlign = aHAlign;
        }

        private static TsgcReportBand AddBand(TsgcReportPage aPage, TsgcReportBandType aType,
            string aName, double aHeight)
        {
            TsgcReportBand oBand = aPage.Bands.Add();
            oBand.Name = aName;
            oBand.BandType = aType;
            oBand.Height = aHeight;
            return oBand;
        }

        private static TsgcReportItem AddText(TsgcReportBand aBand, string aText,
            double aLeft, double aTop, double aWidth, string aStyle = "Base")
        {
            TsgcReportItem oItem = aBand.Items.Add();
            oItem.Kind = TsgcReportItemKind.rikText;
            oItem.Name = aBand.Name + aBand.Items.Count.ToString(CultureInfo.InvariantCulture);
            oItem.Text.Text = aText;
            oItem.Left = aLeft;
            oItem.Top = aTop;
            oItem.Width = aWidth;
            oItem.Height = 14;
            oItem.StyleName = aStyle;
            return oItem;
        }

        public static void BuildSample(TsgcReport aReport)
        {
            aReport.Units = TsgcReportUnits.ruPoints;
            aReport.Title = "Invoice " + CS_INVOICE;
            AddStyle(aReport, "Base", 10, false);
            AddStyle(aReport, "Right", 10, false, TsgcReportHAlign.rhaRight);
            AddStyle(aReport, "Bold", 10, true);
            AddStyle(aReport, "BoldRight", 10, true, TsgcReportHAlign.rhaRight);
            AddStyle(aReport, "Title", 18, true);

            TsgcReportPage oPage = aReport.Pages.Add();
            oPage.Name = "Invoice";
            oPage.PaperSize = TsgcReportPaperSize.rpsA4;
            oPage.Margins.Left = 40;
            oPage.Margins.Top = 40;
            oPage.Margins.Right = 40;
            oPage.Margins.Bottom = 40;
            // a rotated, semi transparent text watermark behind the content
            oPage.Watermark.Kind = TsgcReportWatermarkKind.rwkText;
            oPage.Watermark.Text = "DRAFT";
            oPage.Watermark.Font.Name = "Arial";
            oPage.Watermark.Font.Size = 96;
            oPage.Watermark.Font.Bold = true;
            oPage.Watermark.Rotation = -45;
            oPage.Watermark.Opacity = 20;

            TsgcReportBand oBand = AddBand(oPage, TsgcReportBandType.rbtReportTitle, "Title", 110);
            AddText(oBand, "Invoice " + CS_INVOICE, 0, 0, 515, "Title").Height = 24;
            // rich text: HTML-like markup with [expressions]
            TsgcReportItem oItem = oBand.Items.Add();
            oItem.Kind = TsgcReportItemKind.rikRichText;
            oItem.Name = "Customer";
            oItem.Left = 0;
            oItem.Top = 32;
            oItem.Width = 515;
            oItem.Height = 70;
            oItem.StyleName = "Base";
            oItem.RichText.Markup = "<b>Bill to:</b> <i>Acme Corporation</i><br>" +
                "221 Market Street, Springfield<br>" +
                "Payment terms: <u>30 days</u>, issued on [Date]<br>" +
                "<font color=\"#C00000\">Please quote the invoice number on payment.</font>";

            oBand = AddBand(oPage, TsgcReportBandType.rbtColumnHeader, "Header", 20);
            oBand.RepeatOnEveryPage = true;
            AddText(oBand, "Product", 0, 2, 290, "Bold");
            AddText(oBand, "Qty", 300, 2, 60, "BoldRight");
            AddText(oBand, "Price", 370, 2, 60, "BoldRight");
            AddText(oBand, "Amount", 440, 2, 75, "BoldRight");

            oBand = AddBand(oPage, TsgcReportBandType.rbtMasterData, "Line", 16);
            oBand.DataSourceName = "Lines";
            AddText(oBand, "[Lines.Product]", 0, 1, 290);
            AddText(oBand, "[Lines.Qty]", 300, 1, 60, "Right");
            AddText(oBand, "[Lines.Price]", 370, 1, 60, "Right").Text.DisplayFormat = "0.00";
            AddText(oBand, "[Lines.Amount]", 440, 1, 75, "Right").Text.DisplayFormat = "0.00";

            oBand = AddBand(oPage, TsgcReportBandType.rbtReportSummary, "Summary", 200);
            AddText(oBand, "Total", 0, 6, 300, "Bold");
            AddText(oBand, "[Sum(Lines.Amount)]", 440, 6, 75, "BoldRight").Text.DisplayFormat = "0.00";
            AddText(oBand, "Sales by region and year", 0, 40, 300, "Bold");
            // crosstab: Region rows x Year columns, Sum of Amount, with totals
            oItem = oBand.Items.Add();
            oItem.Kind = TsgcReportItemKind.rikCrosstab;
            oItem.Name = "SalesCrosstab";
            oItem.Left = 0;
            oItem.Top = 60;
            oItem.Width = 360;
            oItem.Height = 100;
            oItem.StyleName = "Base";
            oItem.Crosstab.DataSourceName = "Sales";
            oItem.Crosstab.RowFields.Text = "Region";
            oItem.Crosstab.ColumnFields.Text = "Sales.Year";
            TsgcReportCrosstabMeasure oMeasure = oItem.Crosstab.Measures.Add();
            oMeasure.Expression = "Sales.Amount";
            oMeasure.Aggregate = TsgcReportAggregateKind.rakSum;
            oMeasure.DisplayFormat = "0";
            oItem.Crosstab.HeaderStyleName = "Bold";
            oItem.Crosstab.CellStyleName = "Right";
            oItem.Crosstab.TotalStyleName = "BoldRight";
            oItem.Crosstab.CellWidth = 80;
            oItem.Crosstab.CellHeight = 16;

            oBand = AddBand(oPage, TsgcReportBandType.rbtPageFooter, "PageFooter", 20);
            AddText(oBand, "Page [Page] of [TotalPages]", 315, 4, 200, "Right");
        }

        public string LoadSample(TDesigner aDesigner)
        {
            string vFile = Path.Combine(OutputFolder(), "invoice_sample.json");
            TsgcReport oReport = new TsgcReport();
            try
            {
                BuildSample(oReport);
                sgcReports_Definition.sgcReportSaveToJSONFile(oReport, vFile);
            }
            finally
            {
                oReport.Dispose();
            }
            aDesigner.LoadFromFile(vFile);
            return vFile;
        }

        public string ExportTo(string aFormat)
        {
            string vFile = Path.Combine(OutputFolder(), "invoice." + aFormat.ToLowerInvariant());
            TsgcReportPreparedPages oPages = Engine.Prepare();
            if (aFormat == "PDF")
                PDF.SaveToFile(oPages, vFile);
            else if (aFormat == "DOCX")
                DOCX.SaveToFile(oPages, vFile);
            else
                HTML.SaveToFile(oPages
// ... trimmed
```
