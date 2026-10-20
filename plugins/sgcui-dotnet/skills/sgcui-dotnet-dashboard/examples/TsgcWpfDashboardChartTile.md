# TsgcWpfDashboardChartTile - Example

From the shipped demo `Dashboard\DashboardDesignerWpf\MainWindow.xaml.cs`, trimmed to the parts that touch
`TsgcWpfDashboardChartTile`. Open the demo for the whole program.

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

        private void DoCreateTiles()
        {
            TsgcWpfDashboardChartTile oChart = new TsgcWpfDashboardChartTile();
            oChart.Name = "tileRegion";
            oChart.Title = "Revenue by region";
            oChart.SetCell(sgcDashboard_Layout.sgcDashboardCell(0, 0, 6, 3));
            Dashboard.Tiles.Add(oChart);
            oChart.DataSource = dsSales;
            oChart.ArgumentColumn = "Region";
            oChart.ValueColumns.Add("Revenue");

            TsgcWpfDashboardGaugeTile oGauge = new TsgcWpfDashboardGaugeTile();
            oGauge.Name = "tileGauge";
            oGauge.Title = "Revenue vs target";
            oGauge.SetCell(sgcDashboard_Layout.sgcDashboardCell(6, 0, 6, 3));
            Dashboard.Tiles.Add(oGauge);
            oGauge.GaugeKind = TsgcDashboardGaugeKind.dgkRadial;
            // the range first: a value bound before it would be clamped
            oGauge.Minimum = 0;
            oGauge.Maximum = Math.Round(FTotal * 1.25 / 100000) * 100000;
            oGauge.DataSource = dsSales;
            oGauge.ValueColumn = "Revenue";
            oGauge.Aggregate = TsgcDashboardAggregate.dagSum;

            TsgcWpfDashboardGridTile oGrid = new TsgcWpfDashboardGridTile();
            oGrid.Name = "tileGrid";
            oGrid.Title = "Sales";
            oGrid.SetCell(sgcDashboard_Layout.sgcDashboardCell(0, 3, 12, 3));
            Dashboard.Tiles.Add(oGrid);
            oGrid.DataSource = dsSales;
            foreach (string vColumn in new[] { "Region", "Country", "Product", "Month", "Units", "Revenue" })
                oGrid.Columns.Add(vColumn);
        }

        private void DoTileAdded(object Sender, TsgcWpfDashboardTileEventArgs e)
        {
            TsgcWpfDashboardTile oTile = e.Tile;
            // the range of a gauge first: a value bound before it would be clamped
            if (oTile is TsgcWpfDashboardGaugeTile)
                ((TsgcWpfDashboardGaugeTile)oTile).Maximum = 5000;
            if (oTile is TsgcWpfDashboardDataTile)
                ((TsgcWpfDashboardDataTile)oTile).DataSource = dsSales;
            if (oTile is TsgcWpfDashboardChartTile)
            {
                TsgcWpfDashboardChartTile oChart = (TsgcWpfDashboardChartTile)oTile;
                oTile.Title = "Revenue by month";
                oChart.ArgumentColumn = "Month";
                oChart.ValueColumns.Clear();
                oChart.ValueColumns.Add("Revenue");
            }
            else if (oTile is TsgcWpfDashboardGaugeTile)
            {
                oTile.Title = "Units";
                ((TsgcWpfDashboardGaugeTile)oTile).ValueColumn = "Units";
            }
            else if (oTile is TsgcWpfDashboardGridTile)
                oTile.Title = "Sales";
            else if (oTile is TsgcWpfDashboardPivotTile)
            {
                TsgcWpfDashboardPivotTile oPivot = (TsgcWpfDashboardPivotTile)oTile;
                oTile.Title = "Revenue by region and product";
                oPivot.RowField = "Region";
                oPivot.ColumnField = "Product";
                oPivot.ValueField = "Revenue";
            }
            DoUpdateStatus();
        }

        private void DoRunTest()
        {
            try
            {
                DoEvents();
#if !SGC_COMMUNITY
                // the panel lists the plain tile and every registered kind
                string vKinds = "tile ";
                for (int i = 0; i < sgcDashboard_Tiles.sgcDashboardTileClassCount(); i++)
                {
                    TsgcDashboardTileClassInfo oInfo = sgcDashboard_Tiles.sgcDashboardTileClassInfo(i);
                    if (oInfo.Framework == TsgcWpfDashboard.CS_DASHBOARD_FRAMEWORK)
                        vKinds += oInfo.Kind + " ";
                }
                ListBox oPalette = FindChild<ListBox>(DesignPanel, null);
                DoCheck("palette lists the kinds: " + vKinds.Trim(), vKinds.Contains("chart") && vKinds.Contains("gauge") &&
                    vKinds.Contains("grid") && vKinds.Contains("pivot") && (oPalette != null) &&
                    (oPalette.Items.Count == vKinds.Trim().Split(' ').Length));

                // EditMode through the check box of the panel: a click, as the user does
                CheckBox oEditMode = FindChild<CheckBox>(DesignPanel, null);
                oEditMode.IsChecked = true;
                oEditMode.RaiseEvent(new RoutedEventArgs(ButtonBase.ClickEvent));
                DoEvents();
                DoCheck("edit mode check box turns EditMode on", Dashboard.EditMode);

                // AddTile + Undo / Redo
                int vCount = TileCount;
                TsgcWpfDashboardTile oTile = Dashboard.AddTile("pivot");
                DoEvents();
                DoCheck("AddTile creates a pivot tile", oTile is TsgcWpfDashboardPivotTile);
                string vName = "";
                if (oTile != null)
                {
                    vName = oTile.Name;
                    TsgcWpfDashboardPivotTile oPivot = oTile as TsgcWpfDashboardPivotTile;
                    DoCheck("TileAdded binds the data source", (oPivot != null) && (oPivot.DataSource == dsSales) &&
                        (oPivot.View.TableRowCount() == 204));
                }
                DoCheck("tile count grows by one", TileCount == vCount + 1);
                DoCheck("CanUndo after AddTile", Dashboard.CanUndo);
                Dashboard.Undo();
                DoEvents();
                DoCheck("Undo removes the added tile", (TileCount == vCount) && (FindTile(vName) == null
// ... trimmed
```
