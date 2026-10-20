# TsgcAvaloniaDashboard - Example

From the shipped demo `Navigation\SidebarAppAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaDashboard`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Input;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcDashboard;
using esegece.sgcNavigation;
using esegece.sgcUICore;

        private readonly TsgcAvaloniaDashboard Dashboard;
        public TFRMSidebarApp(string aTestFile)
        {
            FTestFile = aTestFile;
            Title = "sgcNavigation Avalonia - SidebarApp: a sidebar that switches the pages of an application";
            Width = 1000;
            Height = 640;

            pnlTop = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(8), Spacing = 8 };
            cbTheme = new ComboBox { Width = 110 };
            cbTheme.Items.Add("Light");
            cbTheme.Items.Add("Dark");
            cbTheme.SelectedIndex = 0;
            cbTheme.SelectionChanged += (s, e) =>
                DoApplyTheme(cbTheme.SelectedIndex == 1 ? TsgcUITheme.utDark : TsgcUITheme.utLight);
            lblStatus = new TextBlock { Text = "Click an item of the bar", VerticalAlignment = VerticalAlignment.Center };
            pnlTop.Children.Add(new TextBlock { Text = "Theme:", VerticalAlignment = VerticalAlignment.Center });
            pnlTop.Children.Add(cbTheme);
            pnlTop.Children.Add(lblStatus);

            Nav = new TDemoNavigationBar();
            Nav.Images = DoBuildImages();
            Nav.AnimateCollapse = true;
            // a menu button at the top of the bar collapses and expands it
            Nav.ShowMenuButton = true;
            DoAddItem("Dashboard", 0, "", "Orders and revenue KPI cards", true);
            DoAddItem("Inbox", 1, "12", "Twelve unread messages", true);
            DoAddItem("Reports", 2, "New", "Monthly reports", true);
            DoAddItem("Billing", 3, "", "Billing is not part of this plan", false);
            DoAddItem("Settings", 4, "", "Application settings", true);
            // Settings is pinned in the footer at the bottom of the bar, after a divider
            Nav.Items[4].Placement = TsgcNavigationItemPlacement.nipFooter;
            Nav.SelectedIndex = 0;
            Nav.OnItemClick = NavItemClick;
            Nav.OnSelectionChange = NavSelectionChange;

            Dashboard = new TsgcAvaloniaDashboard { RowHeight = 110 };
            kpiOrders = DoAddKPI("Orders", "Orders today", 0);
            kpiRevenue = DoAddKPI("Revenue", "Revenue", 6);
            FPages[0] = Dashboard;
            FPages[1] = DoNewPage("Inbox: twelve unread messages");
            FPages[2] = DoNewPage("Reports: the monthly reports");
            FPages[3] = DoNewPage("Billing");
            FPages[4] = DoNewPage("Settings: application settings");
            Panel pnlPages = new Panel();
            foreach (Control oPage in FPages)
                pnlPages.Children.Add(oPage);

            DockPanel oRoot = new DockPanel();
            DockPanel.SetDock(pnlTop, Dock.Top);
            DockPanel.SetDock(Nav, Dock.Left);
            oRoot.Children.Add(pnlTop);
            oRoot.Children.Add(Nav);
            oRoot.Children.Add(pnlPages);
            Content = oRoot;

            // a first batch of values so the sparklines start filled
            for (int i = 1; i <= 30; i++)
                DoFeed();
            tmrFeed = new DispatcherTimer { Interval = TimeSpan.FromSeconds(1) };
            tmrFeed.Tick += (s, e) => DoFeed();
            tmrFeed.Start();
            NavSelectionChange(null);

            if (FTestFile != null)
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Position = new PixelPoint(-32000, -32000);
                ShowInTaskbar = false;
                ShowActivated = false;
                Opened += (s, e) => Dispatcher.UIThread.Post(DoRunTest, DispatcherPriority.Background);
            }
            else
                WindowStartupLocation = WindowStartupLocation.CenterScreen;
        }

        private TsgcAvaloniaKPICard DoAddKPI(string aTileTitle, string aCardTitle, int aCol)
        {
            TsgcAvaloniaKPICard oCard = new TsgcAvaloniaKPICard { Title = aCardTitle };
            TsgcAvaloniaDashboardTile oTile = new TsgcAvaloniaDashboardTile
            {
                Title = aTileTitle,
                Col = aCol,
                Row = 0,
                ColSpan = 6,
                RowSpan = 2,
                Content = oCard
            };
            Dashboard.Tiles.Add(oTile);
            return oCard;
        }
```
