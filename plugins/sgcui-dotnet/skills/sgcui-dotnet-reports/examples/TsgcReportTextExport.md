# TsgcReportTextExport - Example

From the shipped demo `Reports\Exports\MainForm.cs`, trimmed to the parts that touch
`TsgcReportTextExport`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Text;
using System.Windows.Forms;
using esegece.sgcReports;

        private TsgcReportTextExport textExport;
        private void InitializeComponent()
        {
            Text = "sgcReports - Exports Demo";
            Font = new Font("Segoe UI", 9F);
            ClientSize = new Size(900, 700);
            StartPosition = FormStartPosition.CenterScreen;

#if !SGC_COMMUNITY
            // the chart and pivot table items of the sgcCharts and sgcPivotGrid bridges
            // (custom item types 'Chart' and 'PivotTable'); the assemblies register them
            // when they load, Register() makes sure they are loaded and is idempotent
            sgcReportsCharts_Item.Register();
            sgcReportsPivotGrid_Item.Register();
#endif

            sgcReport = new TsgcReport();
            sgcEngine = new TsgcReportEngine();
            sgcEngine.Report = sgcReport;
            srcOrders = new TsgcReportJSONSource();
            srcOrders.SourceName = "Orders";
            srcRegions = new TsgcReportJSONSource();
            srcRegions.SourceName = "Regions";
            pdfExport = new TsgcReportPDFExport();
            pdfExport.Title = "Orders";
            pdfExport.Language = "en-US";
            xlsxExport = new TsgcReportXLSXExport();
            xlsxExport.SheetName = "Orders";
            csvExport = new TsgcReportCSVExport();
            imageExport = new TsgcReportImageExport();
            imageExport.DPI = 96;
#if !SGC_COMMUNITY
            docxExport = new TsgcReportDOCXExport();
#endif
            htmlExport = new TsgcReportHTMLExport();
#if !SGC_COMMUNITY
            odtExport = new TsgcReportODTExport();
            odtExport.Mode = TsgcReportODTMode.omFixed;
            odtExport.Title = "Orders";
            rtfExport = new TsgcReportRTFExport();
#endif
            odsExport = new TsgcReportODSExport();
            odsExport.SheetName = "Orders";
            svgExport = new TsgcReportSVGExport();
            textExport = new TsgcReportTextExport();

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 122 };
            btnPDF = new Button { Text = "PDF", Left = 8, Top = 8, Width = 90, Height = 25 };
            btnPDF.Click += btnPDFClick;
            btnXLSX = new Button { Text = "XLSX", Left = 104, Top = 8, Width = 90, Height = 25 };
            btnXLSX.Click += btnXLSXClick;
            btnCSV = new Button { Text = "CSV", Left = 200, Top = 8, Width = 90, Height = 25 };
            btnCSV.Click += btnCSVClick;
            btnPNG = new Button { Text = "PNG pages", Left = 296, Top = 8, Width = 90, Height = 25 };
            btnPNG.Click += btnPNGClick;
            btnDOCX = new Button { Text = "DOCX", Left = 392, Top = 8, Width = 90, Height = 25 };
            btnDOCX.Click += btnDOCXClick;
            btnHTML = new Button { Text = "HTML", Left = 488, Top = 8, Width = 90, Height = 25 };
            btnHTML.Click += btnHTMLClick;
            // the formats of the second row: OpenDocument text and spreadsheet, RTF, SVG, plain text
            btnODT = new Button { Text = "ODT", Left = 8, Top = 39, Width = 90, Height = 25 };
            btnODT.Click += btnODTClick;
            btnODS = new Button { Text = "ODS", Left = 104, Top = 39, Width = 90, Height = 25 };
            btnODS.Click += btnODSClick;
            btnRTF = new Button { Text = "RTF", Left = 200, Top = 39, Width = 90, Height = 25 };
            btnRTF.Click += btnRTFClick;
            btnSVG = new Button { Text = "SVG pages", Left = 296, Top = 39, Width = 90, Height = 25 };
            btnSVG.Click += btnSVGClick;
            btnTXT = new Button { Text = "Text", Left = 392, Top = 39, Width = 90, Height = 25 };
            btnTXT.Click += btnTXTClick;
            memoLog = new TextBox
            {
                Left = 8,
                Top = 72,
                Width = 884,
                Height = 44,
                Anchor = AnchorStyles.Left | AnchorStyles.Top | AnchorStyles.Right,
                Multiline = true,
                ReadOnly = true,
                ScrollBars = ScrollBars.Vertical
            };
            pnlTop.Controls.Add(btnPDF);
            pnlTop.Controls.Add(btnXLSX);
            pnlTop.Controls.Add(btnCSV);
            pnlTop.Controls.Add(btnPNG);
            pnlTop.Controls.Add(btnDOCX);
            pnlTop.Controls.Add(btnHTML);
            pnlTop.Controls.Add(btnODT);
            pnlTop.Controls.Add(btnODS);
            pnlTop.Controls.Add(btnRTF);
            pnlTop.Controls.Add(btnSVG);
            pnlTop.Controls.Add(btnTXT);
            pnlTop.Controls.Add(memoLog);
#if SGC_COMMUNITY
            // the DOCX, ODT and RTF exports are Registered features (SGC_REPORTS_ADVANCED)
            btnDOCX.Enabled = false;
            btnODT.Enabled = false;
            btnRTF.Enabled = false;
#endif

            sgcPreview = new TsgcReportPreviewVCL();
            sgcPreview.Dock = DockStyle.Fill;

            Controls.Add(sgcPreview);
            Controls.Add(pnlTop);

            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                Shown += (s, e) => BeginInvoke(new Action(DoRunTest));
            }
            Load += FormLoad;
        }
```
