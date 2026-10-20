# TsgcAvaloniaNavigationBreadcrumb - Example

From the shipped demo `Navigation\NavigationShellAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaNavigationBreadcrumb`. Open the demo for the whole program.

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
using Avalonia.Media.Imaging;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcNavigation;
using esegece.sgcUICore;

        private readonly TsgcAvaloniaNavigationBreadcrumb Crumb;
        public TFRMNavigationShell(string aTestFile, string aSnapshotFile)
        {
            FTestFile = aTestFile;
            FSnapshotFile = aSnapshotFile;
            Title = "sgcNavigation Avalonia - NavigationShell: tree, tabs, breadcrumb and command palette";
            Width = 1100;
            Height = 700;
            FImages = DoBuildImages();

            StackPanel pnlTop = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(8, 4), Spacing = 12 };
            chkDark = new CheckBox { Content = "Dark theme" };
            chkDark.IsCheckedChanged += (s, e) => DoApplyTheme(chkDark.IsChecked == true ? TsgcUITheme.utDark : TsgcUITheme.utLight);
            chkRTL = new CheckBox { Content = "Right to left" };
            chkRTL.IsCheckedChanged += (s, e) => DoApplyRTL(chkRTL.IsChecked == true);
            btnPalette = new Button { Content = "Commands (Ctrl+Shift+P)" };
            btnPalette.Click += (s, e) => DoShowPalette();
            lblStatus = new TextBlock { VerticalAlignment = VerticalAlignment.Center };
            pnlTop.Children.Add(chkDark);
            pnlTop.Children.Add(chkRTL);
            pnlTop.Children.Add(btnPalette);
            pnlTop.Children.Add(lblStatus);

            // the bar: tree mode, three levels, search row on top
            Nav = new TsgcAvaloniaNavigationBar();
            Nav.Mode = TsgcNavigationMode.nbmTree;
            Nav.ShowSearch = true;
            Nav.SearchPlaceholder = "Search";
            Nav.ExpandedWidth = 240;
            Nav.Images = FImages;
            DoBuildTree();
            Nav.OnSelectionChange = NavSelectionChange;

            // the tabs and the breadcrumb linked to the bar
            Tabs = new TsgcAvaloniaNavigationTabs { Height = 36, ShowNewButton = true };
            Tabs.Images = FImages;
            Tabs.OnTabChange = TabsTabChange;
            Tabs.OnTabClose = TabsTabClose;
            Tabs.OnNewTab = s => DoNewTab();
            Crumb = new TsgcAvaloniaNavigationBreadcrumb { Height = 32 };
            Crumb.Images = FImages;
            Crumb.NavigationBar = Nav;
            pnlPages = new Panel();

            DockPanel pnlMain = new DockPanel();
            DockPanel.SetDock(Tabs, Dock.Top);
            DockPanel.SetDock(Crumb, Dock.Top);
            pnlMain.Children.Add(Tabs);
            pnlMain.Children.Add(Crumb);
            pnlMain.Children.Add(pnlPages);

            pnlRoot = new DockPanel();
            DockPanel.SetDock(pnlTop, Dock.Top);
            DockPanel.SetDock(Nav, Dock.Left);
            pnlRoot.Children.Add(pnlTop);
            pnlRoot.Children.Add(Nav);
            pnlRoot.Children.Add(pnlMain);
            Content = pnlRoot;

#if !SGC_COMMUNITY
            // the palette: the bar is a command source, plus five commands of its own
            Palette = new TDemoCommandPalette();
            Palette.Owner = this;
            Palette.Images = FImages;
            Palette.Sources.AddSource(Nav);
            DoAddCommand("New tab", "Ctrl+T", s => DoNewTab());
            DoAddCommand("Close tab", "Ctrl+W", s => DoCloseTab());
            DoAddCommand("Toggle theme", "", s => chkDark.IsChecked = chkDark.IsChecked != true);
            DoAddCommand("Toggle right to left", "", s => chkRTL.IsChecked = chkRTL.IsChecked != true);
            DoAddCommand("Focus search", "", s => DoFocusSearch());
            Palette.OnExecute = (s, aInfo) => lblStatus.Text = "Command: " + aInfo.Caption;
            // the palette is not a control: dispose it with the window
            Closed += (s, e) => Palette.Dispose();
#endif

            DoApplyTheme(TsgcUITheme.utLight);
            // the first page: Inbox
            Nav.SelectedIndex = 1;
            NavSelectionChange(null);

            if ((FTestFile != null) || (FSnapshotFile != null))
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Position = new PixelPoint(-32000, -32000);
                ShowInTaskbar = false;
                ShowActivated = false;
                if (FTestFile != null)
                    Opened += (s, e) => Dispatcher.UIThread.Post(DoRunTest, DispatcherPriority.Background);
                else
                    Opened += (s, e) => Dispatcher.UIThread.Post(DoStartSnapshot, DispatcherPriority.Background);
            }
            else
                WindowStartupLocation = WindowStartupLocation.CenterScreen;
        }
```
