# TsgcWpfDashboardAI - Example

From the shipped demo `Dashboard\BasicWpf\MainWindow.xaml.cs`, trimmed to the parts that touch
`TsgcWpfDashboardAI`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using System.Windows.Threading;
using System.Threading.Tasks;
using esegece.sgcDashboard;
using esegece.sgcGrid;
using esegece.sgcUICore;

        private readonly TsgcWpfDashboardAI DashboardAI;
        public MainWindow(string aTestFile)
        {
            FTestFile = aTestFile;
            InitializeComponent();
            DoLoadOrders();
            // the engines, the engine list and the suggestions are declared in
            // MainWindow.xaml; the dashboard and the grid are set here
            GridAI = (TsgcGridAI)FindResource("GridAI");
            DashboardAI = (TsgcWpfDashboardAI)FindResource("DashboardAI");
            GridAI.Grid = gridOrders;
            DashboardAI.Dashboard = Dashboard;
            QueryBar.OnAnswered += (s, e) => DoLog("Query: " + QueryBar.Explanation);
            Closed += (s, e) =>
            {
                tmrFeed.Stop();
                DashboardAI.Dispose();
                GridAI.Dispose();
            };
            kpiRevenue.AccentColor = 0xFF0969DA;
            kpiUsers.AccentColor = 0xFF1A7F37;
            kpiCPU.AccentColor = 0xFFBF8700;
            kpiOrders.AccentColor = 0xFF8250DF;
            // a first batch of values so the sparklines are not empty at start
            for (int i = 1; i <= 30; i++)
                DoFeedAll(false);
            tmrFeed = new DispatcherTimer { Interval = TimeSpan.FromSeconds(1) };
            tmrFeed.Tick += (s, e) => DoFeedAll(true);
            DoLog("Dashboard started, 7 tiles on a 12 column grid");
            if (FTestFile != null)
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Left = -32000;
                Top = -32000;
                ShowInTaskbar = false;
                ContentRendered += (s, e) => Dispatcher.BeginInvoke(new Action(DoRunTest), DispatcherPriority.Background);
            }
            else
                tmrFeed.Start();
        }
```
