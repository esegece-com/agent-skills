# TsgcWinFormsDashboard - Example

From the shipped demo `Grid\GridAndChart\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsDashboard`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcDashboard;
using esegece.sgcGrid;
using esegece.sgcUICore;

        private readonly TsgcWinFormsDashboard Dashboard;
        public TFRMGridAndChart(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcGrid - GridAndChart: the grid rows drive a sgcCharts chart on a sgcDashboard";
            ClientSize = new Size(1000, 560);
            StartPosition = FormStartPosition.CenterScreen;

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 40 };
            btnRandomize = new Button { Text = "Randomize y", Left = 12, Top = 8, Width = 100 };
            btnAddPoint = new Button { Text = "Add point", Left = 118, Top = 8, Width = 90 };
            chkDark = new CheckBox { Text = "Dark", Left = 222, Top = 11, Width = 60 };
            lblInfo = new Label { Left = 290, Top = 12, Width = 700, AutoSize = false };
            pnlTop.Controls.AddRange(new Control[] { btnRandomize, btnAddPoint, chkDark, lblInfo });

            Dashboard = new TsgcWinFormsDashboard { Dock = DockStyle.Fill, Columns = 12, RowHeight = 110 };

            // the grid: one row per point, keyed by x; y can be edited in place
            // in the Registered edition
            Grid = new TsgcWinFormsGrid();
            TsgcGridColumn oColumn = Grid.Columns.Add("x", "x", TsgcGridDataType.gdtInteger);
            oColumn.Width = 60;
            oColumn.Editable = false;
            Grid.Columns.Add("y", "y", TsgcGridDataType.gdtFloat).DisplayFormat = "0.00";
#if !SGC_COMMUNITY
            Grid.ReadOnly = false;
#endif
            DoAddTile("Grid rows", 0, 0, 4, 4, Grid);

            // the chart: a line series fed by the table source
            Chart = new TsgcChart();
            Chart.Title.Text = "Grid rows as a line";
            Chart.Legend.Visible = false;
            Chart.MaxFPS = 30;
            if (Chart.Axes.Count == 0)
            {
                TsgcChartAxis oAxis = Chart.Axes.Add();
                oAxis.Name = "X";
                oAxis.Position = TsgcChartAxisPosition.capBottom;
                oAxis = Chart.Axes.Add();
                oAxis.Name = "Y";
            }
            Chart.Axes[0].Title = "x";
            if (Chart.Axes.Count > 1)
                Chart.Axes[1].Title = "y";
            serLine = new TsgcChartSeries_Line();
            serLine.Chart = Chart;
            serLine.Title = "y";
            WinFormsChart = new TsgcWinFormsChart();
            WinFormsChart.Chart = Chart;
            DoAddTile("sgcCharts: TsgcChartDataSource_Table", 4, 0, 8, 4, WinFormsChart);
            Controls.Add(Dashboard);
            Controls.Add(pnlTop);

            DoLoadRows();
            dsTable = new TsgcChartDataSource_Table();
            dsTable.Series = serLine;
            dsTable.XColumn = "x";
            dsTable.YColumn = "y";
            dsTable.Table = Grid;
            dsTable.Active = true;
            // the first load; later the source reloads on every change of the grid data
            dsTable.LoadFromTable();

            btnRandomize.Click += (s, e) => DoRandomize();
            btnAddPoint.Click += (s, e) => DoAddPoint();
            chkDark.CheckedChanged += (s, e) => DoApplyTheme(chkDark.Checked ? TsgcUITheme.utDark : TsgcUITheme.utLight);
            Grid.OnSelectionChange += (s, e) => DoSelectionChange();
            FormClosed += (s, e) => dsTable.Dispose();
            lblInfo.Text = "Select a row, edit y, randomize or add a point: the chart follows the grid";

            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                Shown += (s, e) => BeginInvoke(new Action(DoRunTest));
            }
        }

        private void DoAddTile(string aTitle, int aCol, int aRow, int aColSpan, int aRowSpan, Control aContent)
        {
            TsgcWinFormsDashboardTile oTile = new TsgcWinFormsDashboardTile();
            oTile.Title = aTitle;
            oTile.SetCell(sgcDashboard_Layout.sgcDashboardCell(aCol, aRow, aColSpan, aRowSpan));
            aContent.Dock = DockStyle.Fill;
            oTile.Controls.Add(aContent);
            Dashboard.Controls.Add(oTile);
        }
```
