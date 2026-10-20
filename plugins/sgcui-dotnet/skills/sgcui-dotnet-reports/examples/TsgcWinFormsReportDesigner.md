# TsgcWinFormsReportDesigner - Example

From the shipped demo `Reports\ReportDesigner\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsReportDesigner`. Open the demo for the whole program.

```csharp
using System;
using System.Diagnostics;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcReports;
using ReportDesignerSample;

        private readonly TsgcWinFormsReportDesigner FDesigner;
        public TFRMReportDesigner(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcReports Report Designer (Windows Forms)";
            Font = new Font("Segoe UI", 9F);
            ClientSize = new Size(1280, 820);
            StartPosition = FormStartPosition.CenterScreen;

            FSample = new TInvoiceSample();

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 40 };
            int vLeft = 8;
            DoButton("New", ref vLeft, btnNewClick);
            DoButton("Open...", ref vLeft, btnOpenClick);
            DoButton("Save...", ref vLeft, btnSaveClick);
            DoButton("Sample", ref vLeft, btnSampleClick);
            DoButton("Preview", ref vLeft, btnPreviewClick);
            DoButton("Export PDF", ref vLeft, (s, e) => DoExport("PDF"));
            DoButton("Export DOCX", ref vLeft, (s, e) => DoExport("DOCX"));
            DoButton("Export HTML", ref vLeft, (s, e) => DoExport("HTML"));
            memoLog = new TextBox
            {
                Dock = DockStyle.Bottom,
                Height = 70,
                Multiline = true,
                ReadOnly = true,
                ScrollBars = ScrollBars.Vertical
            };

            // the designer edits FSample.Engine.Report; its data sources fill the data
            // tree and the inspector choices and are registered with the engine
            FDesigner = new TsgcWinFormsReportDesigner { Dock = DockStyle.Fill };
            FDesigner.Engine = FSample.Engine;
            FDesigner.AddDataSource(FSample.Lines);
            FDesigner.AddDataSource(FSample.Sales);

            Controls.Add(FDesigner);
            Controls.Add(memoLog);
            Controls.Add(pnlTop);

            Log("Sample invoice loaded from " + FSample.LoadSample(FDesigner));

            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
            }
            Shown += (s, e) => BeginInvoke(new Action(DoShown));
            // the designer goes before the engine and the report it edits
            FormClosed += (s, e) => FDesigner.Dispose();
        }
```
