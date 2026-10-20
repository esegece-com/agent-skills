# TsgcReportPreviewVCL - Example

From the shipped demo `Reports\Fluent\MainForm.cs`, trimmed to the parts that touch
`TsgcReportPreviewVCL`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcReports;

        private TsgcReportPreviewVCL FPreview;
        public MainForm()
        {
            Text = "sgcReports .NET - Fluent builder";
            ClientSize = new Size(900, 700);
            StartPosition = FormStartPosition.CenterScreen;

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 41 };
            pnlTop.Controls.Add(NewButton("Save PDF", 8, (s, e) => SavePDF()));
            pnlTop.Controls.Add(NewButton("Save XLSX", 96, (s, e) => SaveXLSX()));
            pnlTop.Controls.Add(NewButton("Save CSV", 184, (s, e) => SaveCSV()));
            pnlTop.Controls.Add(NewButton("Save PNG", 272, (s, e) => SavePNG()));
            lblStatus = new Label { Left = 368, Top = 13, AutoSize = true, Text = "" };
            pnlTop.Controls.Add(lblStatus);

            BuildReport();

            // the preview renders the report through the engine of the builder
            FPreview = new TsgcReportPreviewVCL();
            FPreview.Dock = DockStyle.Fill;
            Controls.Add(FPreview);
            Controls.Add(pnlTop);
            FPreview.BringToFront();
            FPreview.Engine = FBuilder.Engine;
            FPreview.Prepare();
        }
```
