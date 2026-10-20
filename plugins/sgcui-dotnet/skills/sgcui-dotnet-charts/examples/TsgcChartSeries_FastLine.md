# TsgcChartSeries_FastLine - Example

From the shipped demo `Charts\LiveLineWpf\MainWindow.xaml.cs`, trimmed to the parts that touch
`TsgcChartSeries_FastLine`. Open the demo for the whole program.

```csharp
using System;
using System.Diagnostics;
using System.Globalization;
using System.Threading;
using System.Windows;
using System.Windows.Threading;
using esegece.sgcCharts;
using Microsoft.Win32;

        private readonly TsgcChartSeries_FastLine FLine;
        public MainWindow()
        {
            FChart = new TsgcChart();
            FChart.Title.Text = "Live feed: 100,000 points per second";
            FChart.MaxFPS = 60;
            FLine = new TsgcChartSeries_FastLine();
            FLine.Title = "Signal";
            FLine.Capacity = CS_CAPACITY;
            FLine.Chart = FChart;
            DataContext = this;
            InitializeComponent();
            FStatusTimer = new DispatcherTimer(TimeSpan.FromMilliseconds(500), DispatcherPriority.Normal,
                OnStatusTimer, Dispatcher);
            FStatusWatch.Start();
            Closed += OnWindowClosed;
        }
```
