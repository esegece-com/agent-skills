# TsgcAvaloniaScheduler - Example

From the shipped demo `Suite\MigrateToAvalonia\Avalonia\TMigrateWindow.cs`, trimmed to the parts that touch
`TsgcAvaloniaScheduler`. Open the demo for the whole program.

```csharp
using System;
using System.Diagnostics;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Threading;
using esegece.sgcCharts;
using esegece.sgcGrid;
using esegece.sgcPlanner;

        private readonly TsgcAvaloniaScheduler FScheduler;
        public TMigrateWindow(string aTestFolder)
        {
            FTestFolder = aTestFolder;
            // HOST: the window and its layout
            Title = "sgcUI migration sample (Avalonia)";
            Width = 1200;
            Height = 800;
            WindowStartupLocation = WindowStartupLocation.CenterScreen;
            Grid oLayout = new Grid
            {
                ColumnDefinitions = new ColumnDefinitions("6*,4*"),
                RowDefinitions = new RowDefinitions("55*,45*")
            };
            FGrid = new TsgcAvaloniaGrid();
            FChart = new TsgcAvaloniaChart();
            FScheduler = new TsgcAvaloniaScheduler();
            Grid.SetColumn(FChart, 1);
            Grid.SetRow(FScheduler, 1);
            Grid.SetColumnSpan(FScheduler, 2);
            oLayout.Children.Add(FGrid);
            oLayout.Children.Add(FChart);
            oLayout.Children.Add(FScheduler);
            Content = oLayout;

            // HOST: Avalonia reaches the UI thread with Dispatcher.UIThread.Post
            FModel = new TMigrateModel(aAction => Dispatcher.UIThread.Post(aAction));

            // SAME on every host: the shared columns, footer and group sums
            TMigrateModel.ConfigureGrid(FGrid.Columns);
            FGrid.ShowFooter = true;
            FGrid.GroupSummaries = true;
            // HOST: Avalonia binds with ItemsSource, as WPF (WinForms: DataSource)
            FGrid.ItemsSource = FModel.Orders;
            // SAME on every host: the shared chart model and planner data
            FChart.Chart = FModel.Chart;
            TMigrateModel.ConfigureScheduler(FScheduler.Options);
            FScheduler.Data = FModel.Planner;
            FScheduler.View = TsgcPlannerSchedulerViewKind.psvWorkWeek;
            FScheduler.Date = TMigrateModel.CS_WEEK;

            // HOST: the first moment the window is on screen
            if (FTestFolder != null)
                Opened += (s, e) => Dispatcher.UIThread.Post(DoSelfTest, DispatcherPriority.Background);
            Closed += (s, e) => FModel.Dispose();
        }
```
