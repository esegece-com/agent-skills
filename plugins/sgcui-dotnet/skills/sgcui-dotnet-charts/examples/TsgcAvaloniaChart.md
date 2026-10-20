# TsgcAvaloniaChart - Example

From the shipped demo `Charts\BusinessChartsAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaChart`. Open the demo for the whole program.

```csharp
using System;
using System.Diagnostics;
using System.Globalization;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Layout;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcCharts;

        private readonly TsgcAvaloniaChart[] FViews;
        public TFRMBusinessCharts(double aAutoClose)
        {
            FAutoClose = aAutoClose;
            Title = "sgcCharts .NET: BusinessCharts (Avalonia)";
            Width = 1100;
            Height = 700;
            WindowStartupLocation = WindowStartupLocation.CenterScreen;

            FTabs = new TabControl();
            FViews = new TsgcAvaloniaChart[FCharts.Charts.Length];
            for (int i = 0; i < FViews.Length; i++)
            {
                FViews[i] = new TsgcAvaloniaChart();
                FViews[i].Chart = FCharts.Charts[i];
                TabItem oItem = new TabItem();
                oItem.Header = TBusinessCharts.CS_PAGE_NAMES[i];
                oItem.Content = FViews[i];
                FTabs.Items.Add(oItem);
            }
            FTabs.SelectedIndex = 0;

            ComboBox oTheme = new ComboBox();
            oTheme.ItemsSource = TBusinessCharts.CS_THEMES;
            oTheme.SelectedIndex = 0;
            oTheme.SelectionChanged += (s, e) => FCharts.ApplyTheme(oTheme.SelectedIndex);
            Button oAdd = new Button();
            oAdd.Content = "Add row";
            oAdd.Click += (s, e) => FCharts.AddRow();
            Button oEdit = new Button();
            oEdit.Content = "Edit chart...";
            oEdit.Click += async (s, e) => await FViews[FTabs.SelectedIndex].ShowEditorAsync(this);
            StackPanel oBar = new StackPanel();
            oBar.Orientation = Orientation.Horizontal;
            oBar.Spacing = 8;
            oBar.Margin = new Thickness(8, 4);
            oBar.Children.Add(new TextBlock { Text = "Theme", VerticalAlignment = VerticalAlignment.Center });
            oBar.Children.Add(oTheme);
            oBar.Children.Add(oAdd);
            oBar.Children.Add(oEdit);

            DockPanel oPanel = new DockPanel();
            DockPanel.SetDock(oBar, Dock.Top);
            oPanel.Children.Add(oBar);
            oPanel.Children.Add(FTabs);
            Content = oPanel;

            FTimer = new DispatcherTimer();
            FTimer.Interval = TimeSpan.FromMilliseconds(100);
            FTimer.Tick += OnTimer;
            if (FAutoClose > 0)
                FTimer.Start();
        }

        private void OnTimer(object Sender, EventArgs e)
        {
            double vNow = FClock.Elapsed.TotalSeconds;
            int vPage = FTabs.SelectedIndex;
            if ((vPage >= 0) && (FViews[vPage].FrameCount > 0) && (vNow >= FNextPage))
            {
                FNextPage = vNow + Math.Min(1, FAutoClose / (FViews.Length + 2));
                FCharts.AddRow();
                FTabs.SelectedIndex = (vPage + 1) % FViews.Length;
            }
            if (vNow >= FAutoClose)
            {
                FTimer.Stop();
                int vPainted = 0;
                foreach (TsgcAvaloniaChart oView in FViews)
                    if (oView.FrameCount > 0)
                        vPainted++;
                string vReport;
                TBusinessApp.ExitCode = FCharts.SelfTest("BusinessChartsAvalonia", vNow, vPainted, out vReport) ? 0 : 1;
                Console.WriteLine(vReport);
                Close();
            }
        }

        protected override void OnClosed(EventArgs e)
        {
            FTimer.Stop();
            foreach (TsgcAvaloniaChart oView in FViews)
                oView.Chart = null;
            FCharts.Dispose();
            base.OnClosed(e);
        }
```
