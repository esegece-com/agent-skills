# TsgcWpfDashboardPivotTile - Example

From the shipped demo `Dashboard\DashboardDesignerWpf\MainWindow.xaml.cs`, trimmed to the parts that touch
`TsgcWpfDashboardPivotTile`. Open the demo for the whole program.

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
                DoCheck("Undo removes the added tile", (TileCount == vCount) && (FindTile(vName) == null));
                DoCheck("CanRedo after Undo", Dashboard.CanRedo);
                Dashboard.Redo();
                DoEvents();
                TsgcWpfDashboardPivotTile oRedone = FindTile(vName) as TsgcWpfDashboardPivotTile;
                DoCheck("Redo adds the tile again", (oRedone != null) && (oRedone.RowField == "Region") &&
                    (oRedone.DataSource == dsSales));
                Dashboard.Undo();
                DoEvents();

                // property edit through the panel + Undo / Redo
                TsgcWpfDashboardChartTile oChart = FindTile("tileRegion") as TsgcWpfDashboardChartTile;
                Dashboard.SelectedTile = oChart;
                DoEvents();
                DoCheck("panel shows the chart properties", FindChild<FrameworkElement>(DesignPanel, "ArgumentColumn") != null);
                DoCheck("ApplyProperty accepts ArgumentColumn", DesignPanel.ApplyProperty("ArgumentColumn", "Country"));
                DoEvents();
                DoCheck("chart groups the 12 countries", (oChart.ArgumentColumn == "Country") &&
                    (oChart.View.TableRowCount() == 12));
                Dashboard.Undo();
                DoEvents();
                oChart = FindTile("tileRegion") as TsgcWpfDashboardChartTile;
                DoCheck("Undo restores the property", (oChart != null) && (oChart.ArgumentColumn == "Region") &&
                    (oChart.View.TableRowCount() == 4));
                Dashboard.Redo();
                DoEvents();
                oChart = FindTile("tileRegion") as TsgcWpfDashboardChartTile;
                DoCheck("Redo applies the pr
// ... trimmed
```
