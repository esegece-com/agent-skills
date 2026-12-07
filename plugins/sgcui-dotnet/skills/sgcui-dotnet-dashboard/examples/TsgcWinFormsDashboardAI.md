# TsgcWinFormsDashboardAI - Example

From the shipped demo `Dashboard\Basic\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsDashboardAI`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Threading.Tasks;
using System.Windows.Forms;
using esegece.sgcDashboard;
using esegece.sgcGrid;
using esegece.sgcUICore;

        private readonly TsgcWinFormsDashboardAI DashboardAI;
        public TFRMBasic(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcDashboard - Basic: KPI cards, a log and a list on a tile grid";
            ClientSize = new Size(1100, 640);
            StartPosition = FormStartPosition.CenterScreen;

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 40 };
            lblTheme = new Label { Text = "Theme:", Left = 12, Top = 12, AutoSize = true };
            cbTheme = new ComboBox { Left = 64, Top = 8, Width = 110, DropDownStyle = ComboBoxStyle.DropDownList };
            cbTheme.Items.AddRange(new object[] { "Light", "Dark" });
            cbTheme.SelectedIndex = 0;
            cbTheme.SelectedIndexChanged += (s, e) => DoThemeChange();
            btnPublish = new Button { Text = "Publish to web...", Left = 190, Top = 7, Width = 130 };
            btnPublish.Click += (s, e) => DoPublish();
            pnlTop.Controls.Add(lblTheme);
            pnlTop.Controls.Add(cbTheme);
            pnlTop.Controls.Add(btnPublish);

            Dashboard = new TsgcWinFormsDashboard();
            Dashboard.Dock = DockStyle.Fill;
            Dashboard.Columns = 12;
            Dashboard.RowHeight = 110;
            kpiRevenue = DoAddKPI("Revenue", 0, 0, "Revenue", "$", "Today, USD", 0xFF0969DA);
            kpiUsers = DoAddKPI("Users", 3, 0, "Active users", "U", "Signed in now", 0xFF1A7F37);
            kpiCPU = DoAddKPI("CPU", 6, 0, "CPU load", "%", "Cluster average", 0xFFBF8700);
            kpiOrders = DoAddKPI("Orders", 9, 0, "Open orders", "#", "Waiting for shipment", 0xFF8250DF);
            memoLog = new TextBox { Multiline = true, ReadOnly = true, ScrollBars = ScrollBars.Vertical, BorderStyle = BorderStyle.None };
            DoAddTile("Event log", 0, 2, 8, 3, memoLog);
            lstServers = new ListBox { BorderStyle = BorderStyle.None, IntegralHeight = false };
            lstServers.Items.AddRange(new object[] { "web-01   online", "web-02   online", "db-01    online",
                "cache-01 degraded", "queue-01 online", "backup   offline" });
            DoAddTile("Servers", 8, 2, 4, 3, lstServers);
            // the orders grid sits below the other tiles, so the dashboard scrolls
            // and a grid question brings the tile into view
            gridOrders = new TsgcWinFormsGrid();
            gridOrders.Columns.Add("order", "Order").Width = 90;
            gridOrders.Columns.Add("region", "Region").Width = 110;
            gridOrders.Columns.Add("product", "Product").Width = 120;
            gridOrders.Columns.Add("quantity", "Quantity", TsgcGridDataType.gdtInteger).Width = 90;
            TsgcGridColumn oAmount = gridOrders.Columns.Add("amount", "Amount", TsgcGridDataType.gdtFloat);
            oAmount.Width = 110;
            oAmount.DisplayFormat = "#,##0.00";
            tileOrders = DoAddTile("Order lines", 0, 5, 12, 3, gridOrders);
            DoLoadOrders();

            // the AI query bar: DashboardAI routes the question to a tile, GridAI
            // answers the grid questions; neither has a Provider, so the rule based
            // router and parser answer. Assign a TsgcUIAIEventProvider (OnRequest
            // calls the LLM of your choice) to both to let an LLM answer
            GridAI = new TsgcGridAI { Grid = gridOrders };
            DashboardAI = new TsgcWinFormsDashboardAI { Dashboard = Dashboard };
            DashboardAI.Engines.Add(GridAI);
            QueryBar = new TsgcWinFormsAIQueryBar
            {
                Dock = DockStyle.Top,
                Target = DashboardAI,
                TextPrompt = "Ask the dashboard, for example: " + CS_KPI_QUESTION
            };
            foreach (string vSuggestion in CS_SUGGESTIONS)
                QueryBar.Suggestions.Add(vSuggestion);
            QueryBar.OnAnswered += (s, e) =>
            {
                if (DashboardAI.LastTile != null)
                    DoLog("Asked the " + DashboardAI.LastTile.Title + " tile: " + QueryBar.Explanation);
            };
            FormClosed += (s, e) =>
            {
                DashboardAI.Dispose();
                GridAI.Dispose();
            };

            Controls.Add(Dashboard);
            Controls.Add(QueryBar);
            Controls.Add(pnlTop);

            // a first batch of values so the sparklines are not empty at start
            for (int i = 1; i <= 30; i++)
                DoFeedAll(false);
            tmrFeed = new Timer { Interval = 1000 };
            tmrFeed.Tick += (s, e) => DoFeedAll(true);
            DoLog("Dashboard started, 7 tiles on a 12 column grid");

            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                Shown += (s, e) => BeginInvoke(new Action(DoRunTest));
            }
            else
                tmrFeed.Enabled = true;
        }
```
