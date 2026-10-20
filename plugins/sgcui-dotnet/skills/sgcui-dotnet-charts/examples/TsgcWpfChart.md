# TsgcWpfChart - Example

From the shipped demo `Charts\BusinessChartsWpf\MainWindow.xaml.cs`, trimmed to the parts that touch
`TsgcWpfChart`. Open the demo for the whole program.

```csharp
using System;
using System.Diagnostics;
using System.Globalization;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Threading;
using esegece.sgcCharts;

        private readonly TsgcWpfChart[] FViews;
        public MainWindow()
        {
            InitializeComponent();
            string[] vArgs = Environment.GetCommandLineArgs();
            for (int i = 1; i < vArgs.Length - 1; i++)
                if (string.Equals(vArgs[i], "-seconds", StringComparison.OrdinalIgnoreCase))
                    FAutoClose = double.Parse(vArgs[i + 1], CultureInfo.InvariantCulture);

            FViews = new TsgcWpfChart[FCharts.Charts.Length];
            for (int i = 0; i < FViews.Length; i++)
            {
                FViews[i] = new TsgcWpfChart();
                FViews[i].Chart = FCharts.Charts[i];
                tabCharts.Items.Add(new TabItem { Header = TBusinessCharts.CS_PAGE_NAMES[i], Content = FViews[i] });
            }
            tabCharts.SelectedIndex = 0;
            cboTheme.ItemsSource = TBusinessCharts.CS_THEMES;
            cboTheme.SelectedIndex = 0;

            FTimer.Interval = TimeSpan.FromMilliseconds(100);
            FTimer.Tick += OnTimer;
            if (FAutoClose > 0)
                FTimer.Start();
        }

        private void OnTimer(object sender, EventArgs e)
        {
            double vNow = FClock.Elapsed.TotalSeconds;
            int vPage = tabCharts.SelectedIndex;
            if ((FViews[vPage].FrameCount > 0) && (vNow >= FNextPage))
            {
                FNextPage = vNow + Math.Min(1, FAutoClose / (FViews.Length + 2));
                FCharts.AddRow();
                tabCharts.SelectedIndex = (vPage + 1) % FViews.Length;
            }
            if (vNow >= FAutoClose)
            {
                FTimer.Stop();
                int vPainted = 0;
                foreach (TsgcWpfChart oView in FViews)
                    if (oView.FrameCount > 0)
                        vPainted++;
                string vReport;
                int vExitCode = FCharts.SelfTest("BusinessChartsWpf", vNow, vPainted, out vReport) ? 0 : 1;
                Console.WriteLine(vReport);
                Application.Current.Shutdown(vExitCode);
            }
        }

        protected override void OnClosed(EventArgs e)
        {
            FTimer.Stop();
            foreach (TsgcWpfChart oView in FViews)
                oView.Chart = null;
            FCharts.Dispose();
            base.OnClosed(e);
        }
```
