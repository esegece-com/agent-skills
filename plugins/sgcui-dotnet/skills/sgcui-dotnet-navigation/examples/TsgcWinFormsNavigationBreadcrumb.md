# TsgcWinFormsNavigationBreadcrumb - Example

From the shipped demo `Navigation\NavigationShell\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsNavigationBreadcrumb`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Drawing.Drawing2D;
using System.Drawing.Imaging;
using System.IO;
using System.Runtime.InteropServices;
using System.Windows.Forms;
using esegece.sgcNavigation;
using esegece.sgcUICore;

        private readonly TsgcWinFormsNavigationBreadcrumb Crumb;
        public TFRMNavigationShell(string aTestFile, string aSnapshotFile)
        {
            FTestFile = aTestFile;
            FSnapshotFile = aSnapshotFile;
            Text = "sgcNavigation - NavigationShell: tree, tabs, breadcrumb and command palette";
            ClientSize = new Size(1100, 680);
            StartPosition = FormStartPosition.CenterScreen;

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 41 };
            chkDark = new CheckBox { Text = "Dark theme", Left = 8, Top = 10, Width = 100 };
            chkDark.CheckedChanged += (s, e) => DoApplyTheme(chkDark.Checked ? TsgcUITheme.utDark : TsgcUITheme.utLight);
            chkRTL = new CheckBox { Text = "Right to left", Left = 116, Top = 10, Width = 110 };
            chkRTL.CheckedChanged += (s, e) => DoApplyRTL(chkRTL.Checked);
            btnPalette = new Button { Text = "Commands (Ctrl+Shift+P)", Left = 236, Top = 8, Width = 170, Height = 25 };
            btnPalette.Click += (s, e) => DoShowPalette();
            lblStatus = new Label { Left = 424, Top = 12, Width = 600, AutoSize = false, Height = 20 };
            pnlTop.Controls.Add(chkDark);
            pnlTop.Controls.Add(chkRTL);
            pnlTop.Controls.Add(btnPalette);
            pnlTop.Controls.Add(lblStatus);

            imgIcons = new ImageList { ImageSize = new Size(16, 16), ColorDepth = ColorDepth.Depth32Bit };
            DoBuildImages();

            // the bar: tree mode, three levels, search row on top
            Nav = new TsgcWinFormsNavigationBar();
            Nav.Dock = DockStyle.Left;
            Nav.Mode = TsgcNavigationMode.nbmTree;
            Nav.ShowSearch = true;
            Nav.SearchPlaceholder = "Search";
            Nav.Images = imgIcons;
            Nav.ExpandedWidth = 240;
            DoBuildTree();
            Nav.OnSelectionChange = NavSelectionChange;

            // the right side: tabs, breadcrumb and the page area
            pnlMain = new Panel { Dock = DockStyle.Fill };
            pnlPages = new Panel { Dock = DockStyle.Fill };
            Crumb = new TsgcWinFormsNavigationBreadcrumb { Dock = DockStyle.Top, Height = 32 };
            Crumb.Images = imgIcons;
            Crumb.NavigationBar = Nav;
            Tabs = new TsgcWinFormsNavigationTabs { Dock = DockStyle.Top, Height = 36 };
            Tabs.Images = imgIcons;
            Tabs.ShowNewButton = true;
            Tabs.OnTabChange = TabsTabChange;
            Tabs.OnTabClose = TabsTabClose;
            Tabs.OnNewTab = s => DoNewTab();
            pnlMain.Controls.Add(pnlPages);
            pnlMain.Controls.Add(Crumb);
            pnlMain.Controls.Add(Tabs);

            Controls.Add(pnlMain);
            Controls.Add(Nav);
            Controls.Add(pnlTop);

#if !SGC_COMMUNITY
            // the palette: the bar is a command source, plus five commands of its own
            Palette = new TDemoCommandPalette();
            Palette.OwnerForm = this;
            Palette.Images = imgIcons;
            Palette.Sources.AddSource(Nav);
            DoAddCommand("New tab", "Ctrl+T", s => DoNewTab());
            DoAddCommand("Close tab", "Ctrl+W", s => DoCloseTab());
            DoAddCommand("Toggle theme", "", s => chkDark.Checked = !chkDark.Checked);
            DoAddCommand("Toggle right to left", "", s => chkRTL.Checked = !chkRTL.Checked);
            DoAddCommand("Focus search", "", s => DoFocusSearch());
            Palette.OnExecute = (s, aInfo) => lblStatus.Text = "Command: " + aInfo.Caption;
#endif

            DoApplyTheme(TsgcUITheme.utLight);
            // the first page: Inbox
            Nav.SelectedIndex = 1;
            NavSelectionChange(null);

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
