# TsgcAvaloniaDashboardTile - Example

From the shipped demo `Dashboard\BasicAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaDashboardTile`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcDashboard;
using esegece.sgcGrid;
using esegece.sgcUICore;

        private readonly TsgcAvaloniaDashboardTile tileUsers;
        private readonly TsgcAvaloniaDashboardTile tileOrders;
        public TFRMBasic(string aTestFile)
        {
            FTestFile = aTestFile;
            Title = "sgcDashboard Avalonia - Basic: KPI cards, a log and a list on a tile grid";
            Width = 1100;
            Height = 680;

            cbTheme = new ComboBox { Width = 110, Margin = new Thickness(0, 8), ItemsSource = new[] { "Light", "Dark" },
                SelectedIndex = 0 };
            cbTheme.SelectionChanged += (s, e) => DoThemeChange();
            pnlTop = new StackPanel { Orientation = Orientation.Horizontal };
            pnlTop.Children.Add(new TextBlock { Text = "Theme:", VerticalAlignment = VerticalAlignment.Center,
                Margin = new Thickness(8, 8, 6, 8) });
            pnlTop.Children.Add(cbTheme);

            Dashboard = new TsgcAvaloniaDashboard();
            Dashboard.Columns = 12;
            Dashboard.RowHeight = 110;
            kpiRevenue = DoAddKPI("Revenue", 0, "Revenue", "$", "Today, USD", 0xFF0969DA);
            kpiUsers = DoAddKPI("Users", 3, "Active users", "U", "Signed in now", 0xFF1A7F37);
            tileUsers = (TsgcAvaloniaDashboardTile)Dashboard.Tiles[1];
            kpiCPU = DoAddKPI("CPU", 6, "CPU load", "%", "Cluster average", 0xFFBF8700);
            kpiOrders = DoAddKPI("Orders", 9, "Open orders", "#", "Waiting for shipment", 0xFF8250DF);
            memoLog = new TextBox { IsReadOnly = true, AcceptsReturn = true, TextWrapping = TextWrapping.Wrap };
            DoAddTile("Event log", 0, 2, 8, 3, memoLog);
            lstServers = new ListBox { ItemsSource = new[] { "web-01   online", "web-02   online", "db-01    online",
                "cache-01 degraded", "queue-01 online", "backup   offline" } };
            DoAddTile("Servers", 8, 2, 4, 3, lstServers);
            // the orders grid sits below the other tiles, so the dashboard scrolls
            // and a grid question brings the tile into view
            gridOrders = new TsgcAvaloniaGrid();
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
            DashboardAI = new TsgcAvaloniaDashboardAI { Dashboard = Dashboard };
            DashboardAI.Engines.Add(GridAI);
            QueryBar = new TsgcAvaloniaAIQueryBar
            {
                Margin = new Thickness(8, 0, 8, 6),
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
            Closed += (s, e) =>
            {
                DashboardAI.Dispose();
                GridAI.Dispose();
            };

            DockPanel oRoot = new DockPanel();
            DockPanel.SetDock(pnlTop, Dock.Top);
            DockPanel.SetDock(QueryBar, Dock.Top);
            oRoot.Children.Add(pnlTop);
            oRoot.Children.Add(QueryBar);
            oRoot.Children.Add(Dashboard);
            Content = oRoot;

            // a first batch of values so the sparklines are not empty at start
            for (int i = 1; i <= 30; i++)
                DoFeedAll(false);
            tmrFeed = new DispatcherTimer { Interval = TimeSpan.FromSeconds(1) };
            tmrFeed.Tick += (s, e) => DoFeedAll(true);
            DoLog("Dashboard started, 7 tiles on a 12 column grid");

            if (FTestFile != null)
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Position = new PixelPoint(-32000, -32000);
                ShowInTaskbar = false;
                Opened += (s, e) => Dispatcher.UIThread.Post(DoRunTest, DispatcherPriority.Background);
            }
            else
                tmrFeed.Start();
        }

        private TsgcAvaloniaDashboardTile DoAddTile(string aTitle, int aCol, int aRow, int aColSpan, int aRowSpan,
            Control aContent)
        {
            TsgcAvaloniaDashboardTile oTile = new TsgcAvaloniaDashboardTile();
            oTile.Title = aTitle;
            oTile.SetCell(sgcDashboard_Layout.sgcDashboardCell(aCol, aRow, aColSpan, aRowSpan));
            oTile.Content = aContent;
            Dashboard.Tiles.Add(oTile);
            return oTile;
        }

        private bool DoAllTilesThemed(TsgcUITheme aTheme)
        {
            foreach (TsgcAvaloniaDashboardTile oTile in Dashboard.Tiles)
                if (oTile.Theme != aTheme)
                    return false;
            return true;
        }

        private async Task DoRunBarTest()
        {
            TsgcAvaloniaDashboardTile oCPUTile = (TsgcAvaloniaDashboardTile)Dashboard.Tiles[2];
            DoCheck("the orders grid shows its 24 rows", (gridOrders.Data.RowCount() == CS_ORDERS) &&
                (gridOrders.Data.ViewCount() == CS_ORDERS));
            DoCheck("the query bar asks DashboardAI", QueryBar.Target == DashboardAI);
            DoCheck("no provider: the rule based router and parser answer",
                (DashboardAI.Provider == null) && (GridAI.Provider == null));
            DoCheck("the suggestions hold a grid and a KPI question",
                QueryBar.Suggestions.Contains(CS_GRID_QUESTION) && QueryBar.Suggestions.Contains(CS_KPI_QUESTION));
            DashboardAI.CollectTiles();
            DoCheck("DashboardAI collects the grid tile and the 4 KPI cards", DashboardAI.Tiles.Count == 5);
            DoCheck("the orders tile starts out of view", !DoTileInView(tileOrders));
            DoCheck("nothing to undo before the first question", !DashboardAI.CanUndo);

            // a grid question: routed to the orders tile and answered by GridAI
            int vExpected = DoCountOrders("Europe", 1000);
            DoCheck("the grid question is answered", await DoAsk(CS_GRID_QUESTION));
            DoCheck("the grid question goes to the orders tile", (DashboardAI.LastTile != null) &&
                (DashboardAI.LastTile.Tile == tileOrders) &&
                (DashboardAI.LastTile.Kind == TsgcDashboardAITileKind.datkGrid));
            DoCheck(string.Format("the grid keeps the {0} orders of Europe above 1000", vExpected),
                (vExpected > 0) && (gridOrders.Data.ViewCount() == vExpected));
            DoCheck("the orders tile is scrolled into view", DoTileInView(tileOrders));
            DoCheck("the bar explains the grid answer",
                (QueryBar.Explanation != "") && (QueryBar.Explanation == GridAI.LastExplanation));
            DoCheck("U
// ... trimmed
```
