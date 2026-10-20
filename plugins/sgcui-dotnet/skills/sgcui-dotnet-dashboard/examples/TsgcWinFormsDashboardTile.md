# TsgcWinFormsDashboardTile - Example

From the shipped demo `Dashboard\Suite\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsDashboardTile`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcDashboard;
using esegece.sgcPDF;
using esegece.sgcReports;
using esegece.sgcUICore;

        private readonly TsgcWinFormsDashboardTile tilePDF;
        private readonly TsgcWinFormsDashboardTile tileReport;
        private TsgcWinFormsDashboardTile DoAddTile(string aTitle, int aCol, int aRow, int aColSpan, int aRowSpan,
            Control aContent)
        {
            TsgcWinFormsDashboardTile oTile = new TsgcWinFormsDashboardTile();
            oTile.Title = aTitle;
            oTile.SetCell(sgcDashboard_Layout.sgcDashboardCell(aCol, aRow, aColSpan, aRowSpan));
            if (aContent != null)
            {
                aContent.Dock = DockStyle.Fill;
                oTile.Controls.Add(aContent);
            }
            Dashboard.Controls.Add(oTile);
            return oTile;
        }

        private bool DoThemed(TsgcUITheme aTheme)
        {
            foreach (Control oControl in Dashboard.Controls)
            {
                TsgcWinFormsDashboardTile oTile = oControl as TsgcWinFormsDashboardTile;
                if ((oTile != null) && (oTile.Theme != aTheme))
                    return false;
            }
            return (kpiThroughput.Theme == aTheme) && (kpiLatency.Theme == aTheme) && (Chart.Theme == aTheme);
        }

        private void DoRunTest()
        {
            try
            {
                Dashboard.Arrange();
                Application.DoEvents();
                DoCheck("the dashboard holds six tiles", Dashboard.Controls.Count == 6);
                DoCheck("the chart tile hosts the sgcCharts chart", WinFormsChart.Parent is TsgcWinFormsDashboardTile &&
                    WinFormsChart.Width > 0 && WinFormsChart.Height > 0);
                DoCheck("the chart holds the 40 start points", FLine.Buffer.Count == 40);
                DoCheck("the PDF tile hosts the sgcPDF viewer", FViewer.Parent == tilePDF && FViewer.Width > 0);
                DoCheck("the viewer loaded the one page PDF", FViewer.PageCount == 1);
                DoCheck("the report tile hosts the sgcReports preview", FPreview.Parent == tileReport && FPreview.Width > 0);
                DoCheck("the report preview prepared at least one page", FPreview.PageCount >= 1);
                DoCheck("the KPI cards received the 40 start values", kpiThroughput.KPI.ValueCount == 40 &&
                    kpiLatency.KPI.ValueCount == 40);
                DoFeedAll();
                DoCheck("a timer tick feeds the chart and the cards", FLine.Buffer.Count == 41 &&
                    kpiLatency.KPI.ValueCount == 41);
                Color vLightBack = FViewer.BackgroundColor;
                cbTheme.SelectedIndex = 1;
                Application.DoEvents();
                DoCheck("the dark theme reaches every tile, the cards and the chart", DoThemed(TsgcUITheme.utDark));
                DoCheck("the dark theme reaches the PDF viewer", FViewer.BackgroundColor != vLightBack &&
                    FViewer.BackgroundColor.GetBrightness() < 0.5);
                DoCheck("the dark theme reaches the report preview", FPreview.Viewer.BackgroundColor.GetBrightness() < 0.5);
                DoCheck("the dark theme reaches the hosted log", memoLog.BackColor.GetBrightness() < 0.5);
                cbTheme.SelectedIndex = 0;
                Application.DoEvents();
                DoCheck("the light theme comes back everywhere", DoThemed(TsgcUITheme.utLight) &&
                    FViewer.BackgroundColor.GetBrightness() >= 0.5);
            }
            catch (Exception E)
            {
                DoCheck("unexpected exception: " + E.Message, false);
            }
            FTestLines.Add(string.Format("RESULT: {0} checks, {1} failed", FTestLines.Count, FTestFailed));
            File.WriteAllLines(FTestFile, FTestLines.ToArray());
            TestResult = FTestFailed;
            Close();
        }
```
