# TsgcWinFormsScheduler - Example

From the shipped demo `Suite\MigrateToAvalonia\WinForms\TMigrateForm.cs`, trimmed to the parts that touch
`TsgcWinFormsScheduler`. Open the demo for the whole program.

```csharp
using System;
using System.Diagnostics;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcGrid;
using esegece.sgcPlanner;

        private readonly TsgcWinFormsScheduler FScheduler;
        public TMigrateForm(string aTestFolder)
        {
            FTestFolder = aTestFolder;
            // HOST: the window and its layout
            Text = "sgcUI migration sample (WinForms)";
            Width = 1200;
            Height = 800;
            StartPosition = FormStartPosition.CenterScreen;
            TableLayoutPanel oLayout = new TableLayoutPanel { Dock = DockStyle.Fill, ColumnCount = 2, RowCount = 2 };
            oLayout.ColumnStyles.Add(new ColumnStyle(SizeType.Percent, 60));
            oLayout.ColumnStyles.Add(new ColumnStyle(SizeType.Percent, 40));
            oLayout.RowStyles.Add(new RowStyle(SizeType.Percent, 55));
            oLayout.RowStyles.Add(new RowStyle(SizeType.Percent, 45));
            FGrid = new TsgcWinFormsGrid { Dock = DockStyle.Fill };
            FChart = new TsgcWinFormsChart { Dock = DockStyle.Fill };
            FScheduler = new TsgcWinFormsScheduler { Dock = DockStyle.Fill };
            oLayout.Controls.Add(FGrid, 0, 0);
            oLayout.Controls.Add(FChart, 1, 0);
            oLayout.Controls.Add(FScheduler, 0, 1);
            oLayout.SetColumnSpan(FScheduler, 2);
            Controls.Add(oLayout);

            // HOST: WinForms reaches the UI thread with Control.BeginInvoke
            FModel = new TMigrateModel(aAction => BeginInvoke(aAction));

            // SAME on every host: the shared columns, footer and group sums
            TMigrateModel.ConfigureGrid(FGrid.Columns);
            FGrid.ShowFooter = true;
            FGrid.GroupSummaries = true;
            // HOST: WinForms binds with DataSource (WPF and Avalonia: ItemsSource)
            FGrid.DataSource = FModel.Orders;
            // SAME on every host: the shared chart model and planner data
            FChart.Chart = FModel.Chart;
            TMigrateModel.ConfigureScheduler(FScheduler.Options);
            FScheduler.Data = FModel.Planner;
            FScheduler.View = TsgcPlannerSchedulerViewKind.psvWorkWeek;
            FScheduler.Date = TMigrateModel.CS_WEEK;

            // HOST: the first moment the form is on screen
            if (FTestFolder != null)
                Shown += (s, e) => BeginInvoke(new Action(DoSelfTest));
        }
```
