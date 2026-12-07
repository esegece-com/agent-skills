# TsgcWinFormsNavigationTabbedForm - Example

From the shipped demo `Navigation\TabbedForm\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsNavigationTabbedForm`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcNavigation;
using esegece.sgcUICore;

        private readonly TsgcWinFormsNavigationTabbedForm Frame;
        public TFRMTabbedForm(bool aFirstPages)
        {
            FFirstPages = aFirstPages;
            Text = "sgcNavigation - TabbedForm";
            ClientSize = new Size(960, 600);
            StartPosition = FormStartPosition.CenterScreen;

            // the page area: the Control of every tab is a page of this panel
            pnlPages = new Panel { Dock = DockStyle.Fill };

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 40 };
            lblTheme = new Label { Text = "Theme", Left = 10, Top = 12, Width = 48 };
            cboTheme = new ComboBox { Left = 60, Top = 8, Width = 110, DropDownStyle = ComboBoxStyle.DropDownList };
            cboTheme.Items.AddRange(new object[] { "Light", "Dark", "Fluent" });
            cboTheme.SelectedIndex = FThemeIndex;
            cboTheme.SelectedIndexChanged += ThemeChanged;
            btnNewTab = new Button { Text = "New tab", Left = 184, Top = 7, Width = 90, Height = 26 };
            btnNewTab.Click += (s, e) => DoNewTab();
            btnNewWindow = new Button { Text = "New window", Left = 282, Top = 7, Width = 100, Height = 26 };
            btnNewWindow.Click += (s, e) => DoNewWindow();
            pnlTop.Controls.Add(lblTheme);
            pnlTop.Controls.Add(cboTheme);
            pnlTop.Controls.Add(btnNewTab);
            pnlTop.Controls.Add(btnNewWindow);

            lblStatus = new Label { Dock = DockStyle.Bottom, Height = 24, TextAlign = ContentAlignment.MiddleLeft,
                Padding = new Padding(8, 0, 8, 0) };

            // the tab strip; the tabbed form moves it into the title bar
            Tabs = new TsgcWinFormsNavigationTabs { Dock = DockStyle.Top, Height = 36 };
            Tabs.ShowNewButton = true;
            Tabs.CloseButtons = TsgcNavigationTabCloseButtons.tcbAlways;
            Tabs.OnNewTab = s => DoNewTab();
            Tabs.OnTabChange = TabsTabChange;
            Tabs.OnTabClose = TabsTabClose;

            Controls.Add(pnlPages);
            Controls.Add(lblStatus);
            Controls.Add(pnlTop);
            Controls.Add(Tabs);

            // the frame: themed title bar with the tabs in it
            Frame = new TsgcWinFormsNavigationTabbedForm(this);
            Frame.Tabs = Tabs;
#if !SGC_COMMUNITY
            // a tab dropped outside every strip opens in a new window of this kind
            Frame.TearOffMode = TsgcWinFormsNavigationTearOffMode.ttmNewForm;
            Frame.CreateTearOffForm += TabbedFormCreateTearOffForm;
#endif

            if (FFirstPages)
            {
                DoAddPage("Welcome", "The tabs of this window live in its title bar." + Environment.NewLine +
                    Environment.NewLine + "Click + for a new tab, the cross of a tab closes it. Drag a tab out of " +
                    "the strip to open it in a new window, or drop it on the strip of another window to move it there.");
                DoAddPage("Notes", "A page is a text box: type here.");
                DoAddPage("Ideas", "Every window has the same theme box, the theme applies to all of them.");
            }

            Shown += FormShown;
            Activated += (s, e) => DoSyncTheme();
            FormClosed += FormClosedHandler;
            DoApplyTheme(FThemeIndex);
            DoUpdateStatus();
        }
```
