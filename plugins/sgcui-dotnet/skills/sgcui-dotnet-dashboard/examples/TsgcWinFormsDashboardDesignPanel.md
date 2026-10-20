# TsgcWinFormsDashboardDesignPanel - Example

From the shipped demo `Dashboard\DashboardDesigner\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsDashboardDesignPanel`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Drawing.Imaging;
using System.IO;
using System.Windows.Forms;
using esegece.sgcDashboard;
using esegece.sgcUICore;

        private TsgcWinFormsDashboardDesignPanel DesignPanel;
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
```
