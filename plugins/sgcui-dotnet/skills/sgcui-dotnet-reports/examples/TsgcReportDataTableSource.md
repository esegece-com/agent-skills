# TsgcReportDataTableSource - Example

From the shipped demo `Reports\Invoice\MainForm.cs`, trimmed to the parts that touch
`TsgcReportDataTableSource`. Open the demo for the whole program.

```csharp
using System;
using System.Data;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcReports;

        private TsgcReportDataTableSource srcInvoices;
        private TsgcReportDataTableSource srcLines;
        private void InitializeComponent()
        {
            Text = "sgcReports - Invoice Demo";
            Font = new Font("Segoe UI", 9F);
            ClientSize = new Size(900, 700);
            StartPosition = FormStartPosition.CenterScreen;

            // report, engine, data sources and PDF export (non visual components)
            sgcReport = new TsgcReport();
            sgcEngine = new TsgcReportEngine();
            sgcEngine.Report = sgcReport;

            tblInvoices = new DataTable("Invoices");
            tblLines = new DataTable("Lines");

            srcInvoices = new TsgcReportDataTableSource();
            srcInvoices.SourceName = "Invoices";
            srcInvoices.DataTable = tblInvoices;

            // detail source, linked to the invoices by Lines.Invoice = Invoices.Number
            srcLines = new TsgcReportDataTableSource();
            srcLines.SourceName = "Lines";
            srcLines.MasterSource = srcInvoices;
            srcLines.MasterFields = "Number";
            srcLines.DetailFields = "Invoice";
            srcLines.DataTable = tblLines;

            // a tagged, archivable PDF/A-3a file that is also PDF/UA-1
            pdfExport = new TsgcReportPDFExport();
            pdfExport.PDFA = TsgcReportPDFAMode.rpaA3a;
            pdfExport.PDFUA = true;
            pdfExport.Title = "eSeGeCe invoices";
            pdfExport.Author = "eSeGeCe";
            pdfExport.Language = "en-US";

            // top panel
            pnlTop = new Panel { Dock = DockStyle.Top, Height = 41 };
            btnSavePDF = new Button { Text = "Save PDF/A-3a + PDF/UA", Left = 8, Top = 8, Width = 180, Height = 25 };
            btnSavePDF.Click += btnSavePDFClick;
            lblStatus = new Label { Left = 200, Top = 12, AutoSize = true };
            pnlTop.Controls.Add(btnSavePDF);
            pnlTop.Controls.Add(lblStatus);

            // preview
            sgcPreview = new TsgcReportPreviewVCL();
            sgcPreview.Dock = DockStyle.Fill;
            sgcPreview.Engine = sgcEngine;

            Controls.Add(sgcPreview);
            Controls.Add(pnlTop);

            Load += FormLoad;
        }
```
