# TsgcDiagramStatusBinding - Example

From the shipped demo `Diagram\NetworkStatus\Program.cs`, trimmed to the parts that touch
`TsgcDiagramStatusBinding`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Globalization;
using System.IO;
using System.Threading;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Platform.Storage;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcDiagram;

        private readonly TsgcDiagramStatusBinding FBinding;
        public TNetworkFeed(TsgcDiagramStatusBinding aBinding, string[] aKeys)
        {
            FBinding = aBinding;
            FKeys = aKeys;
        }

        private readonly TsgcDiagramStatusBinding stbNetwork;
        public TFRMNetworkStatus(string aTestFile)
        {
            FTestFile = aTestFile;
            Title = "sgcDiagram NetworkStatus (Avalonia)";
            Width = 1200;
            Height = 780;

            StackPanel pnlTop = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(8) };
            chkFeed = new CheckBox { Content = "Live feed (background thread)", Margin = new Thickness(0, 0, 12, 0),
                VerticalAlignment = VerticalAlignment.Center };
            pnlTop.Children.Add(chkFeed);
            DoButton(pnlTop, "Outage", (s, e) => DoOutage());
            DoButton(pnlTop, "Reset", (s, e) => DoReset());
            DoButton(pnlTop, "Fit", (s, e) => vwDiagram.ZoomToFit());
            DoButton(pnlTop, "Save JSON...", async (s, e) =>
            {
                string vFile = await DoAskSave("Diagram", "*.json", "network.json");
                if (vFile != null)
                    vwDiagram.Diagram.SaveToFile(vFile);
            });
            DoButton(pnlTop, "Export PNG...", async (s, e) =>
            {
                string vFile = await DoAskSave("PNG image", "*.png", "network.png");
                if (vFile != null)
                    vwDiagram.SaveToPNG(vFile);
            });

            // the legend and the log on the right
            StackPanel pnlLegend = new StackPanel { Margin = new Thickness(8) };
            pnlLegend.Children.Add(new TextBlock { Text = "Legend", FontWeight = FontWeight.Bold, Margin = new Thickness(0, 0, 0, 4) });
            pnlLegend.Children.Add(DoLegendItem(CS_GREEN_FILL, CS_GREEN, "OK"));
            pnlLegend.Children.Add(DoLegendItem(CS_AMBER_FILL, CS_AMBER, "Slow, latency over 100 ms"));
            pnlLegend.Children.Add(DoLegendItem(CS_RED_FILL, CS_RED, "Down, blinking badge"));
            pnlLegend.Children.Add(new TextBlock { Text = "Log", FontWeight = FontWeight.Bold, Margin = new Thickness(0, 12, 0, 4) });
            ListBox lbLog = new ListBox { ItemsSource = FLog, Margin = new Thickness(8, 0, 8, 8), FontSize = 12 };
            DockPanel pnlRight = new DockPanel { Width = 280 };
            DockPanel.SetDock(pnlLegend, Dock.Top);
            pnlRight.Children.Add(pnlLegend);
            pnlRight.Children.Add(lbLog);

            lblStatus = new TextBlock { Margin = new Thickness(8, 4, 8, 4) };
            vwDiagram = new TsgcAvaloniaDiagramView { ReadOnly = true };
            DockPanel pnlMain = new DockPanel();
            DockPanel.SetDock(pnlTop, Dock.Top);
            DockPanel.SetDock(lblStatus, Dock.Bottom);
            DockPanel.SetDock(pnlRight, Dock.Right);
            pnlMain.Children.Add(pnlTop);
            pnlMain.Children.Add(lblStatus);
            pnlMain.Children.Add(pnlRight);
            pnlMain.Children.Add(vwDiagram);
            Content = pnlMain;

            DoBuildNetwork();
            // the binding paints the status over the view; the values of other
            // threads are posted to the UI thread
            stbNetwork = new TsgcDiagramStatusBinding
            {
                SynchronizationContext = SynchronizationContext.Current,
                KeySource = TsgcDiagramStatusKeySource.dskData,
                View = vwDiagram
            };
            stbNetwork.OnStatusChanged += (s, aItem, aKey) => DoLogChange(aItem, aKey);
            DoBuildRules();
            DoInitialValues();
            FFeed = new TNetworkFeed(stbNetwork, CS_KEYS);
            chkFeed.IsCheckedChanged += (s, e) =>
            {
                if (chkFeed.IsChecked == true)
                    FFeed.Start();
                else
                    FFeed.Stop();
            };
            Closing += (s, e) =>
            {
                FFeed.Stop();
                stbNetwork.Dispose();
            };

            Opened += (s, e) => Dispatcher.UIThread.Post(DoShown, DispatcherPriority.Background);
            if (FTestFile != null)
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Position = new PixelPoint(-32000, -32000);
                ShowInTaskbar = false;
            }
            else
                WindowStartupLocation = WindowStartupLocation.CenterScreen;
        }
```
