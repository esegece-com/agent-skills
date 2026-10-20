# TsgcWinFormsDashboardPivotTile - Example

From the shipped demo `Dashboard\DashboardDesigner\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsDashboardPivotTile`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Drawing.Imaging;
using System.IO;
using System.Windows.Forms;
using esegece.sgcDashboard;
using esegece.sgcUICore;

        public TFRMDashboardDesigner(string aTestFile, string aSnapshotFile)
        {
            FTestFile = aTestFile;
            FSnapshotFile = aSnapshotFile;
            Text = "sgcDashboard - Designer: the runtime dashboard designer";
            ClientSize = new Size(1280, 760);
            StartPosition = FormStartPosition.CenterScreen;

            // the built-in tile kinds of the palette, AddTile and LoadLayout
            TsgcWinFormsDashboardChartTile.Register();
            TsgcWinFormsDashboardGaugeTile.Register();
            TsgcWinFormsDashboardGridTile.Register();
            TsgcWinFormsDashboardPivotTile.Register();
            TsgcWinFormsDashboardMapTile.Register();

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 40 };
            btnSave = new Button { Text = "Save layout", Left = 12, Top = 8, Width = 100 };
            btnLoad = new Button { Text = "Load layout", Left = 118, Top = 8, Width = 100 };
            pnlTop.Controls.AddRange(new Control[] { btnSave, btnLoad });
            lblStatus = new Label { Dock = DockStyle.Bottom, Height = 26, AutoSize = false,
                TextAlign = ContentAlignment.MiddleLeft, Padding = new Padding(8, 0, 0, 0) };

            Dashboard = new TsgcWinFormsDashboard();
            Dashboard.Dock = DockStyle.Fill;
            Dashboard.Columns = 12;
            Dashboard.RowHeight = 80;
            DoCreateSales();
            DoCreateTiles();
            Controls.Add(Dashboard);

#if !SGC_COMMUNITY
            // assigned before the panel, which chains these events
            Dashboard.OnTileAdded = DoTileAdded;
            Dashboard.OnSelectionChanged = (s) => DoUpdateStatus();
            Dashboard.OnLayoutChanged = (s) => DoUpdateStatus();
            DesignPanel = new TsgcWinFormsDashboardDesignPanel();
            DesignPanel.Name = "DesignPanel";
            DesignPanel.Dock = DockStyle.Right;
            DesignPanel.Width = 300;
            DesignPanel.Dashboard = Dashboard;
            Controls.Add(DesignPanel);
            btnSave.Click += (s, e) => DoSave();
            btnLoad.Click += (s, e) => DoLoad();
#else
            btnSave.Enabled = false;
            btnLoad.Enabled = false;
#endif
            Controls.Add(lblStatus);
            Controls.Add(pnlTop);

#if !SGC_COMMUNITY
            // the dashboard designed last time, with the tiles added at runtime
            if ((FTestFile == null) && (FSnapshotFile == null) && File.Exists(LayoutFile))
                Dashboard.LoadLayoutFromFile(LayoutFile);
#endif
            DoUpdateStatus();

            if ((FTestFile != null) || (FSnapshotFile != null))
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                if (FTestFile != null)
                    Shown += (s, e) => BeginInvoke(new Action(DoRunTest));
                else
                    Shown += (s, e) => BeginInvoke(new Action(DoStartSnapshot));
            }
        }

        private void DoTileAdded(object Sender, TsgcWinFormsDashboardTile aTile)
        {
            // the range of a gauge first: a value bound before it would be clamped
            if (aTile is TsgcWinFormsDashboardGaugeTile)
                ((TsgcWinFormsDashboardGaugeTile)aTile).Maximum = 5000;
            if (aTile is TsgcWinFormsDashboardDataTile)
                ((TsgcWinFormsDashboardDataTile)aTile).DataSource = dsSales;
            if (aTile is TsgcWinFormsDashboardChartTile)
            {
                TsgcWinFormsDashboardChartTile oChart = (TsgcWinFormsDashboardChartTile)aTile;
                aTile.Title = "Revenue by month";
                oChart.ArgumentColumn = "Month";
                oChart.ValueColumns.Clear();
                oChart.ValueColumns.Add("Revenue");
            }
            else if (aTile is TsgcWinFormsDashboardGaugeTile)
            {
                aTile.Title = "Units";
                ((TsgcWinFormsDashboardGaugeTile)aTile).ValueColumn = "Units";
            }
            else if (aTile is TsgcWinFormsDashboardGridTile)
                aTile.Title = "Sales";
            else if (aTile is TsgcWinFormsDashboardPivotTile)
            {
                TsgcWinFormsDashboardPivotTile oPivot = (TsgcWinFormsDashboardPivotTile)aTile;
                aTile.Title = "Revenue by region and product";
                oPivot.RowField = "Region";
                oPivot.ColumnField = "Product";
                oPivot.ValueField = "Revenue";
            }
            else if (aTile is TsgcWinFormsDashboardMapTile)
            {
                TsgcWinFormsDashboardMapTile oMap = (TsgcWinFormsDashboardMapTile)aTile;
                aTile.Title = "Sales by country";
                oMap.LatitudeColumn = "Lat";
                oMap.LongitudeColumn = "Lon";
                oMap.LabelColumn = "Country";
            }
            DoUpdateStatus();
        }

        private void DoRunTest()
        {
            try
            {
                Application.DoEvents();
#if !SGC_COMMUNITY
                // the panel lists the plain tile and every registered kind
                string vKinds = "tile ";
                for (int i = 0; i < sgcDashboard_Tiles.sgcDashboardTileClassCount(); i++)
                {
                    TsgcDashboardTileClassInfo oInfo = sgcDashboard_Tiles.sgcDashboardTileClassInfo(i);
                    if (oInfo.Framework == TsgcWinFormsDashboard.CS_DASHBOARD_FRAMEWORK)
                        vKinds += oInfo.Kind + " ";
                }
                ListBox oPalette = FindChild<ListBox>(DesignPanel, null);
                DoCheck("palette lists the kinds: " + vKinds.Trim(), vKinds.Contains("chart") && vKinds.Contains("gauge") &&
                    vKinds.Contains("grid") && vKinds.Contains("pivot") && vKinds.Contains("map") &&
                    (oPalette != null) && (oPalette.Items.Count == vKinds.Trim().Split(' ').Length));

                // EditMode through the check box of the panel
                CheckBox oEditMode = FindChild<CheckBox>(DesignPanel, null);
                oEditMode.Checked = true;
                Application.DoEvents();
                DoCheck("edit mode check box turns EditMode on", Dashboard.EditMode);

                // AddTile + Undo / Redo
                int vCount = TileCount;
                TsgcWinFormsDashboardTile oTile = Dashboard.AddTile("pivot");
                Application.DoEvents();
                DoCheck("AddTile creates a pivot tile", oTile is TsgcWinFormsDashboardPivotTile);
                string vName = "";
                if (oTile != null)
                {
                    vName = oTile.Name;
                    TsgcWinFormsDashboardPivotTile oPivot = oTile as TsgcWinFormsDashboardPivotTile;
                    DoCheck("OnTileAdded binds the data source", (oPivot != null) && (oPivot.DataSource == dsSales) &&
                        (oPivot.View.TableRowCount() == 204));
                }
                DoCheck("tile count grows by one", TileCount == vCount + 1);
                DoCheck("CanUndo after AddTile", Dashboard.CanUndo);
                Dashboard.Undo();
                Application.DoEvents();
                DoCheck("Undo removes the added tile", (TileCount == vCount) && (FindTile(vName) == null));
                DoCheck("CanRedo after Undo", Dashboard.CanRedo);
                Dashboard.Redo();
                Application.DoEvents();
                TsgcWinFormsDashboardPivotTile oRedone = FindTile(vName) as TsgcWinFormsDashboardPivotTile;
                DoCheck("Redo adds the tile again", (oRedone != null) && (oRedone.RowField == "Region") &&
                    (oRedone.DataSource == dsSales));
                Dashboard.Undo();
                Application.DoE
// ... trimmed
```
