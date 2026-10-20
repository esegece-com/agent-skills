# TsgcWpfScheduler - Example

From the shipped demo `Suite\MigrateToAvalonia\Wpf\TMigrateWindow.cs`, trimmed to the parts that touch
`TsgcWpfScheduler`. Open the demo for the whole program.

```csharp
using System;
using System.Diagnostics;
using System.Threading;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Threading;
using esegece.sgcCharts;
using esegece.sgcGrid;
using esegece.sgcPlanner;

        private readonly TsgcWpfScheduler FScheduler;
        public TMigrateWindow(string aTestFolder)
        {
            FTestFolder = aTestFolder;
            // HOST: the window and its layout
            Title = "sgcUI migration sample (WPF)";
            Width = 1200;
            Height = 800;
            WindowStartupLocation = WindowStartupLocation.CenterScreen;
            Grid oLayout = new Grid();
            oLayout.ColumnDefinitions.Add(new ColumnDefinition { Width = new GridLength(6, GridUnitType.Star) });
            oLayout.ColumnDefinitions.Add(new ColumnDefinition { Width = new GridLength(4, GridUnitType.Star) });
            oLayout.RowDefinitions.Add(new RowDefinition { Height = new GridLength(55, GridUnitType.Star) });
            oLayout.RowDefinitions.Add(new RowDefinition { Height = new GridLength(45, GridUnitType.Star) });
            FGrid = new TsgcWpfGrid();
            FChart = new TsgcWpfChart();
            FScheduler = new TsgcWpfScheduler();
            Grid.SetColumn(FChart, 1);
            Grid.SetRow(FScheduler, 1);
            Grid.SetColumnSpan(FScheduler, 2);
            oLayout.Children.Add(FGrid);
            oLayout.Children.Add(FChart);
            oLayout.Children.Add(FScheduler);
            Content = oLayout;

            // HOST: WPF reaches the UI thread with Dispatcher.BeginInvoke
            FModel = new TMigrateModel(aAction => Dispatcher.BeginInvoke(aAction));

            // SAME on every host: the shared columns, footer and group sums
            TMigrateModel.ConfigureGrid(FGrid.Columns);
            FGrid.ShowFooter = true;
            FGrid.GroupSummaries = true;
            // HOST: WPF binds with ItemsSource (WinForms: DataSource)
            FGrid.ItemsSource = FModel.Orders;
            // SAME on every host: the shared chart model and planner data
            FChart.Chart = FModel.Chart;
            TMigrateModel.ConfigureScheduler(FScheduler.Options);
            FScheduler.Data = FModel.Planner;
            FScheduler.View = TsgcPlannerSchedulerViewKind.psvWorkWeek;
            FScheduler.Date = TMigrateModel.CS_WEEK;

            // HOST: the first moment the window is on screen
            if (FTestFolder != null)
                ContentRendered += (s, e) =>
                    Dispatcher.BeginInvoke(DispatcherPriority.Background, new Action(DoSelfTest));
            Closed += (s, e) => FModel.Dispose();
        }
```
