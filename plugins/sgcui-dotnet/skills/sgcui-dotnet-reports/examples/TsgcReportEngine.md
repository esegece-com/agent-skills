# TsgcReportEngine - Example

From the shipped demo `Reports\ReportParameters\MainForm.cs`, trimmed to the parts that touch
`TsgcReportEngine`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Text;
using System.Windows.Forms;
using esegece.sgcPDF;
using esegece.sgcReports;

        private TsgcReportEngine sgcEngine;
        private void InitializeComponent()
        {
            Text = "sgcReports - Report Parameters Demo";
            Font = new Font("Segoe UI", 9F);
            ClientSize = new Size(1160, 720);
            StartPosition = FormStartPosition.CenterScreen;

            sgcReport = new TsgcReport();
            sgcEngine = new TsgcReportEngine();
            sgcEngine.Report = sgcReport;
            sgcEngine.OnApplyParameters = sgcEngineApplyParameters;
            srcOrders = new TsgcReportJSONSource();
            srcOrders.SourceName = "Orders";
            srcCountries = new TsgcReportJSONSource();
            srcCountries.SourceName = "Countries";

            // left panel: buttons, the run group, the applied values
            pnlLeft = new Panel { Dock = DockStyle.Left, Width = 360 };
            pnlButtons = new Panel { Dock = DockStyle.Top, Height = 40 };
            btnPreview = new Button { Text = "Preview", Left = 8, Top = 8, Width = 100, Height = 27 };
            btnPreview.Click += btnPreviewClick;
            btnParameters = new Button { Text = "Parameters...", Left = 116, Top = 8, Width = 110, Height = 27 };
            btnParameters.Click += btnParametersClick;
            pnlButtons.Controls.Add(btnPreview);
            pnlButtons.Controls.Add(btnParameters);

            grpRun = new GroupBox { Text = "Run with these values", Dock = DockStyle.Top, Height = 150 };
            lblFromDate = new Label { Text = "From date:", Left = 12, Top = 28, Width = 80, Height = 15 };
            dtpFromDate = new DateTimePicker { Left = 100, Top = 24, Width = 140, Format = DateTimePickerFormat.Short };
            lblCountry = new Label { Text = "Country:", Left = 12, Top = 58, Width = 80, Height = 15 };
            cboCountry = new ComboBox { Left = 100, Top = 54, Width = 240, DropDownStyle = ComboBoxStyle.DropDownList };
            lblMinTotal = new Label { Text = "Minimum total:", Left = 12, Top = 88, Width = 86, Height = 15 };
            edtMinTotal = new TextBox { Left = 100, Top = 84, Width = 100, Text = "0" };
            btnRun = new Button { Text = "Run", Left = 100, Top = 112, Width = 100, Height = 27 };
            btnRun.Click += btnRunClick;
            grpRun.Controls.Add(lblFromDate);
            grpRun.Controls.Add(dtpFromDate);
            grpRun.Controls.Add(lblCountry);
            grpRun.Controls.Add(cboCountry);
            grpRun.Controls.Add(lblMinTotal);
            grpRun.Controls.Add(edtMinTotal);
            grpRun.Controls.Add(btnRun);

            lblApplied = new Label
            {
                Text = " Applied values (OnApplyParameters):",
                Dock = DockStyle.Top,
                Height = 22,
                TextAlign = ContentAlignment.MiddleLeft
            };
            memoApplied = new TextBox
            {
                Dock = DockStyle.Fill,
                Multiline = true,
                ReadOnly = true,
                ScrollBars = ScrollBars.Both,
                WordWrap = false,
                Font = new Font("Consolas", 9F)
            };
            // docking order: the Fill control is added first so it gets the remaining space
            pnlLeft.Controls.Add(memoApplied);
            pnlLeft.Controls.Add(lblApplied);
            pnlLeft.Controls.Add(grpRun);
            pnlLeft.Controls.Add(pnlButtons);

            splLeft = new Splitter { Dock = DockStyle.Left, Width = 4 };

            sgcPreview = new TsgcReportPreviewVCL();
            sgcPreview.Dock = DockStyle.Fill;
            sgcPreview.Engine = sgcEngine;
            // rppAuto (the default): Prepare asks the values when a parameter has none
            sgcPreview.ParameterPrompt = TsgcReportParameterPrompt.rppAuto;

            sbStatus = new StatusStrip();
            sbStatusText = new ToolStripStatusLabel { Spring = true, TextAlign = ContentAlignment.MiddleLeft };
            sbStatus.Items.Add(sbStatusText);

            Controls.Add(sgcPreview);
            Controls.Add(splLeft);
            Controls.Add(pnlLeft);
            Controls.Add(sbStatus);

            // the sample data: two JSON files next to the demo, no database
            srcOrders.FileName = FindDataFile("orders.json");
            srcCountries.FileName = FindDataFile("countries.json");
            sgcEngine.AddDataSource(srcOrders);
            sgcEngine.AddDataSource(srcCountries);
            LoadReport();
            LoadCountries();
            dtpFromDate.Value = new DateTime(2026, 1, 1);

            // hidden switch used by the build verification: --test [file.txt]
            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                Shown += (s, e) => BeginInvoke(new Action(DoRunTest));
            }
            else
                // the first run uses the values of the group: no prompt
                Shown += (s, e) => btnRunClick(null, EventArgs.Empty);
            FormClosed += (s, e) => sgcEngine.ClearDataSources();
        }

        private void sgcEngineApplyParameters(object aSender)
        {
            // fired by Prepare after the values are resolved and checked, before the data sources are
            // opened: GetParameterValue gives the values of the run
            FApplyCount++;
            TsgcReportEngine oEngine = (TsgcReportEngine)aSender;
            StringBuilder vText = new StringBuilder();
            vText.Append(string.Format(CultureInfo.InvariantCulture, "Run {0}:", FApplyCount)).Append("\r\n");
            for (int i = 0; i < oEngine.Report.Parameters.Count; i++)
            {
                TsgcReportParameter oParameter = oEngine.Report.Parameters[i];
                object vValue = oEngine.GetParameterValue(oParameter.Name);
                if ((vValue == null) || (vValue is DBNull))
                    vText.Append("  " + oParameter.Name + " = (no value)\r\n");
                else
                    vText.Append("  " + oParameter.Name + " = " +
                        sgcReports_Engine.sgcReportParameterFormat(oParameter.DataType, vValue) + "\r\n");
            }
            memoApplied.AppendText(vText.ToString());
        }

        private static bool DoPrepareError(TsgcReportEngine aEngine, TsgcReportPreparedPages aPages,
            out string aName, out string aMessage)
        {
            // an invalid parameter raises ESgcReportParameterError before the first page;
            // ParameterName names the parameter, the message never the value
            aName = "";
            aMessage = "";
            try
            {
                aEngine.Prepare(aPages);
            }
            catch (ESgcReportParameterError E)
            {
                aName = E.ParameterName;
                aMessage = E.Message;
                return true;
            }
            return false;
        }

        private void DoRunChecks()
        {
            string vName, vMessage, vText, vJSON;
            bool vRaised;
            int vApplied, vRows;
            DoCheck("orders.json found", File.Exists(FindDataFile("orders.json")));
            DoCheck("countries.json found", File.Exists(FindDataFile("countries.json")));
            DoCheck("orders_report.json found", File.Exists(FindDataFile("orders_report.json")));
            DoCheck(Fmt("the definition declares 3 parameters ({0})", sgcReport.Parameters.Count),
                sgcReport.Parameters.Count == 3);
            DoCheck(Fmt("the country combo lists the 6 countries ({0})", FCountryCodes.Count),
                (FCountryCodes.Count == 6) && (cboCountry.Items.Count == 7));

            // headless: an engine with its own data sources and the values set 
// ... trimmed
```
