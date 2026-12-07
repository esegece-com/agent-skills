# TsgcWpfDashboardDesignPanel - Example

From the shipped demo `Dashboard\DashboardDesignerWpf\MainWindow.xaml.cs`, trimmed to the parts that touch
`TsgcWpfDashboardDesignPanel`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Threading;
using esegece.sgcDashboard;
using esegece.sgcUICore;

        private TsgcWpfDashboardDesignPanel DesignPanel;
        public MainWindow(string aTestFile, string aSnapshotFile)
        {
            FTestFile = aTestFile;
            FSnapshotFile = aSnapshotFile;
            InitializeComponent();

            // the built-in tile kinds of the palette, AddTile and LoadLayout
            TsgcWpfDashboardChartTile.Register();
            TsgcWpfDashboardGaugeTile.Register();
            TsgcWpfDashboardGridTile.Register();
            TsgcWpfDashboardPivotTile.Register();
            TsgcWpfDashboardMapTile.Register();

            DoCreateSales();
            DoCreateTiles();

#if !SGC_COMMUNITY
            Dashboard.TileAdded += DoTileAdded;
            Dashboard.SelectionChanged += (s, e) => DoUpdateStatus();
            // assigned before the panel, which chains it
            Dashboard.OnLayoutChanged = (s) => DoUpdateStatus();
            DesignPanel = new TsgcWpfDashboardDesignPanel();
            DesignPanel.Name = "DesignPanel";
            DesignPanel.Width = 300;
            DockPanel.SetDock(DesignPanel, Dock.Right);
            pnlRoot.Children.Insert(pnlRoot.Children.IndexOf(Dashboard), DesignPanel);
            DesignPanel.Dashboard = Dashboard;
            btnSave.Click += (s, e) => DoSave();
            btnLoad.Click += (s, e) => DoLoad();
            // the dashboard designed last time, with the tiles added at runtime
            if ((FTestFile == null) && (FSnapshotFile == null) && File.Exists(LayoutFile))
                Dashboard.LoadLayoutFromFile(LayoutFile);
#else
            btnSave.IsEnabled = false;
            btnLoad.IsEnabled = false;
#endif
            DoUpdateStatus();

            if ((FTestFile != null) || (FSnapshotFile != null))
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Left = -32000;
                Top = -32000;
                ShowInTaskbar = false;
                if (FTestFile != null)
                    ContentRendered += (s, e) => Dispatcher.BeginInvoke(new Action(DoRunTest), DispatcherPriority.Background);
                else
                    ContentRendered += (s, e) => Dispatcher.BeginInvoke(new Action(DoStartSnapshot), DispatcherPriority.Background);
            }
        }
```
