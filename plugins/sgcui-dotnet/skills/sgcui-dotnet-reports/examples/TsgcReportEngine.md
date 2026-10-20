# TsgcReportEngine - Example

From the shipped demo `Reports\JSONDefinition\MainForm.cs`, trimmed to the parts that touch
`TsgcReportEngine`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.IO;
using System.Text;
using System.Windows.Forms;
using esegece.sgcReports;

        private TsgcReportEngine sgcEngine;
        private void InitializeComponent()
        {
            Text = "sgcReports - JSON Definition Demo";
            Font = new Font("Segoe UI", 9F);
            ClientSize = new Size(1200, 750);
            StartPosition = FormStartPosition.CenterScreen;

            sgcReport = new TsgcReport();
            sgcEngine = new TsgcReportEngine();
            sgcEngine.Report = sgcReport;
            srcProducts = new TsgcReportJSONSource();
            srcProducts.SourceName = "Products";

            // left panel: definition memo, data memo and buttons
            pnlLeft = new Panel { Dock = DockStyle.Left, Width = 480 };
            lblDefinition = new Label { Text = " Report definition (JSON)", Dock = DockStyle.Top, Height = 20, TextAlign = ContentAlignment.MiddleLeft };
            memoDefinition = CreateMemo();
            memoDefinition.Dock = DockStyle.Fill;
            lblData = new Label { Text = " Data (JSON array of records, source name Products)", Dock = DockStyle.Bottom, Height = 20, TextAlign = ContentAlignment.MiddleLeft };
            memoData = CreateMemo();
            memoData.Dock = DockStyle.Bottom;
            memoData.Height = 200;
            pnlButtons = new Panel { Dock = DockStyle.Bottom, Height = 41 };
            btnRender = new Button { Text = "Render", Left = 8, Top = 8, Width = 100, Height = 25 };
            btnRender.Click += btnRenderClick;
            btnSaveDefinition = new Button { Text = "Save definition", Left = 116, Top = 8, Width = 120, Height = 25 };
            btnSaveDefinition.Click += btnSaveDefinitionClick;
            pnlButtons.Controls.Add(btnRender);
            pnlButtons.Controls.Add(btnSaveDefinition);
            // docking order: the Fill control is added first so it gets the remaining space
            pnlLeft.Controls.Add(memoDefinition);
            pnlLeft.Controls.Add(lblDefinition);
            pnlLeft.Controls.Add(lblData);
            pnlLeft.Controls.Add(memoData);
            pnlLeft.Controls.Add(pnlButtons);

            splLeft = new Splitter { Dock = DockStyle.Left, Width = 4 };

            sgcPreview = new TsgcReportPreviewVCL();
            sgcPreview.Dock = DockStyle.Fill;
            sgcPreview.Engine = sgcEngine;

            sbStatus = new StatusStrip();
            sbStatusText = new ToolStripStatusLabel { Spring = true, TextAlign = ContentAlignment.MiddleLeft };
            sbStatus.Items.Add(sbStatusText);

            Controls.Add(sgcPreview);
            Controls.Add(splLeft);
            Controls.Add(pnlLeft);
            Controls.Add(sbStatus);

            Load += FormLoad;
        }
```
