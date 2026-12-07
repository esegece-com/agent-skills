# TsgcAvaloniaNavigationTabs - Example

From the shipped demo `Navigation\TabbedFormAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaNavigationTabs`. Open the demo for the whole program.

```csharp
using System;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Media.Imaging;
using Avalonia.Styling;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcNavigation;
using esegece.sgcUICore;

        private readonly TsgcAvaloniaNavigationTabs Tabs;
        public TFRMTabbedForm(bool aFirstPages)
        {
            FFirstPages = aFirstPages;
            Title = "sgcNavigation Avalonia - TabbedForm";
            Width = 960;
            Height = 600;
            WindowStartupLocation = WindowStartupLocation.CenterScreen;

            // the tab strip; the tabbed window moves it into the title bar
            Tabs = new TsgcAvaloniaNavigationTabs { Height = 36 };
            Tabs.ShowNewButton = true;
            Tabs.CloseButtons = TsgcNavigationTabCloseButtons.tcbAlways;
            Tabs.OnNewTab = s => DoNewTab();
            Tabs.OnTabChange = TabsTabChange;
            Tabs.OnTabClose = TabsTabClose;
            DockPanel.SetDock(Tabs, Dock.Top);

            cboTheme = new ComboBox { Width = 110, Margin = new Thickness(0, 7, 12, 7), ItemsSource = CS_THEMES };
            cboTheme.SelectedIndex = FThemeIndex;
            cboTheme.SelectionChanged += (s, e) => ThemeChanged();
            btnNewTab = new Button { Content = "New tab", Margin = new Thickness(0, 7, 8, 7) };
            btnNewTab.Click += (s, e) => DoNewTab();
            btnNewWindow = new Button { Content = "New window", Margin = new Thickness(0, 7, 8, 7) };
            btnNewWindow.Click += (s, e) => DoNewWindow();
            pnlTop = new StackPanel { Orientation = Orientation.Horizontal };
            pnlTop.Children.Add(new TextBlock { Text = "Theme", VerticalAlignment = VerticalAlignment.Center,
                Margin = new Thickness(10, 0, 6, 0) });
            pnlTop.Children.Add(cboTheme);
            pnlTop.Children.Add(btnNewTab);
            pnlTop.Children.Add(btnNewWindow);
            DockPanel.SetDock(pnlTop, Dock.Top);

            lblStatus = new TextBlock { Margin = new Thickness(8, 4, 8, 4) };
            DockPanel.SetDock(lblStatus, Dock.Bottom);

            // the page area: the Control of every tab is a page of this grid
            grdPages = new Grid();

            pnlRoot = new DockPanel();
            pnlRoot.Children.Add(Tabs);
            pnlRoot.Children.Add(pnlTop);
            pnlRoot.Children.Add(lblStatus);
            pnlRoot.Children.Add(grdPages);
            Content = pnlRoot;

            // the frame: themed title bar with the tabs in it
            Frame = new TsgcAvaloniaNavigationTabbedWindow(this, Tabs);
#if !SGC_COMMUNITY
            // a tab dropped outside every strip opens in a new window of this kind
            Frame.TearOffMode = TsgcAvaloniaNavigationTearOffMode.ttmNewForm;
            Frame.CreateTearOffWindow += FrameCreateTearOffWindow;
#endif

            if (FFirstPages)
            {
                DoAddPage("Welcome", "The tabs of this window live in its title bar." + Environment.NewLine +
                    Environment.NewLine + "Click + for a new tab, the cross of a tab closes it. Drag a tab out of " +
                    "the strip to open it in a new window, or drop it on the strip of another window to move it there.");
                DoAddPage("Notes", "A page is a text box: type here.");
                DoAddPage("Ideas", "Every window has the same theme box, the theme applies to all of them.");
            }

            Opened += WindowOpened;
            Activated += (s, e) => DoSyncTheme();
            DoApplyTheme(FThemeIndex);
            DoUpdateStatus();
        }
```
