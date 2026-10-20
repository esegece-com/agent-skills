# TsgcWpfCommandPalette - Example

From the shipped demo `Navigation\DockingShellWpf\MainWindow.xaml.cs`, trimmed to the parts that touch
`TsgcWpfCommandPalette`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Threading;
using esegece.sgcNavigation;
using esegece.sgcUICore;

        private readonly TsgcWpfCommandPalette Palette;
        public MainWindow(string aTestFile)
        {
            FTestFile = aTestFile;
            InitializeComponent();
            chkDark.Checked += (s, e) => DoApplyTheme(TsgcUITheme.utDark);
            chkDark.Unchecked += (s, e) => DoApplyTheme(TsgcUITheme.utLight);

            // the Explorer tree: tree mode, fuzzy search row on top
            Nav = new TsgcWpfNavigationBar();
            Nav.Mode = TsgcNavigationMode.nbmTree;
            Nav.ExpandedWidth = 230;
            Nav.FilterMode = TsgcNavigationFilterMode.nfmFuzzy;
            Nav.ShowSearch = true;
            Nav.SearchPlaceholder = "Search files";
            DoBuildTree();

#if !SGC_COMMUNITY
            FLayoutFile = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, CS_LAYOUT_FILE);
            Nav.OnSelectionChange = NavSelectionChange;
            pnlExplorer = new Grid();
            pnlExplorer.Children.Add(Nav);

            // the Properties: the active panel and document, the options of the document
            lblProps = new TextBlock { Text = "Active panel: none", Margin = new Thickness(0, 0, 0, 10) };
            chkPinned = new CheckBox { Content = "Pinned document", Margin = new Thickness(0, 0, 0, 6) };
            chkPinned.Click += (s, e) => DoPinnedClick();
            chkModified = new CheckBox { Content = "Modified document" };
            chkModified.Click += (s, e) => DoModifiedClick();
            TextBlock lblHint = new TextBlock
            {
                TextWrapping = TextWrapping.Wrap,
                Text = "Drag a caption or a tab to the guides to dock it somewhere else, or drop it away from " +
                    "the guides to float it. The pin button auto hides a tool panel."
            };
            DockPanel pnlOptions = new DockPanel { LastChildFill = false };
            DockPanel.SetDock(lblProps, System.Windows.Controls.Dock.Top);
            DockPanel.SetDock(chkPinned, System.Windows.Controls.Dock.Top);
            DockPanel.SetDock(chkModified, System.Windows.Controls.Dock.Top);
            DockPanel.SetDock(lblHint, System.Windows.Controls.Dock.Bottom);
            pnlOptions.Children.Add(lblProps);
            pnlOptions.Children.Add(chkPinned);
            pnlOptions.Children.Add(chkModified);
            pnlOptions.Children.Add(lblHint);
            pnlProperties = new Border { Padding = new Thickness(10), Child = pnlOptions };

            // the Output: the events of the dock manager
            memOutput = new TextBox
            {
                IsReadOnly = true,
                AcceptsReturn = true,
                TextWrapping = TextWrapping.NoWrap,
                BorderThickness = new Thickness(0),
                FontFamily = new FontFamily("Consolas"),
                FontSize = 12,
                HorizontalScrollBarVisibility = ScrollBarVisibility.Auto,
                VerticalScrollBarVisibility = ScrollBarVisibility.Auto
            };

            // the dock manager: three tool panels and two documents, placed once
            Dock = new TsgcWpfDockManager();
            Dock.DocumentShowNewButton = true;
            Dock.Panels.BeginUpdate();
            try
            {
                DoAddTool("Explorer", "The files of the project", pnlExplorer, TsgcDockPlacement.dplLeft, 240);
                DoAddTool("Properties", "The active panel and document", pnlProperties, TsgcDockPlacement.dplRight, 260);
                DoAddTool("Output", "The events of the dock manager", memOutput, TsgcDockPlacement.dplBottom, 180);
                DoAddDocument("main.pas").Pinned = true;
                DoAddDocument("about.pas");
            }
            finally
            {
                Dock.Panels.EndUpdate();
            }
            Dock.OnPanelClose = DockPanelClose;
            Dock.OnPanelStateChange = DockPanelStateChange;
            Dock.OnActivePanelChange = s => DoUpdateProperties();
            Dock.OnActiveDocumentChange = DockActiveDocumentChange;
            Dock.OnRestorePanel = DockRestorePanel;
            // the new tab button of the document area
            Dock.OnNewDocument = (s, aPanel) => DoNewDocument();
            grdHost.Children.Add(Dock);

            // the palette: the Window commands of the dock manager and the files of the tree
            Palette = new TsgcWpfCommandPalette();
            Palette.OwnerWindow = this;
            Palette.Sources.AddSource(Dock);
            Palette.Sources.AddSource(Nav);
            Palette.Placeholder = "Type a panel, a document or a file";
            Palette.OnExecute = (s, aInfo) => lblStatus.Text = "Command: " + aInfo.Caption;

            btnNew.Click += (s, e) => DoNewDocument();
            btnClose.Click += (s, e) => DoCloseDocument();
            btnPalette.Click += (s, e) => Palette.Show();
            btnReset.Click += (s, e) => DoResetLayout();

            // the Output panel starts auto hidden at the bottom edge
            Dock.Model.SetAutoHide(Dock.Model.FindPanel("Output"), true);
            // the initial layout, used by Reset layout
            FDefaultLayout = Dock.SaveLayout();
            // the layout of the last session once the window is shown (the float
            // windows need a shown owner), never in the self test
            if (FTestFile == null)
                Loaded += (s, e) => DoLoadSavedLayout();
            Closing += (s, e) => DoSaveLayout();
            Closed += (s, e) => DoClearEvents();
#else
            // Community: the dock manager is part of the Registered edition
            btnNew.IsEnabled = false;
            btnClose.IsEnabled = false;
            btnPalette.IsEnabled = false;
            btnReset.IsEnabled = false;
            lblNote = new TextBlock
            {
                Margin = new Thickness(16),
                TextWrapping = TextWrapping.Wrap,
                Text = "The docking manager (tool panels, documents, auto hide, floating windows, layout " +
                    "persistence) and the command palette are part of the Registered edition of sgcNavigation."
            };
            DockPanel pnlCommunity = new DockPanel();
            DockPanel.SetDock(Nav, System.Windows.Controls.Dock.Left);
            pnlCommunity.Children.Add(Nav);
            pnlCommunity.Children.Add(lblNote);
            grdHost.Children.Add(pnlCommunity);
            lblStatus.Text = "Community edition";
#endif

            DoApplyTheme(TsgcUITheme.utLight);
#if !SGC_COMMUNITY
            DoUpdateProperties();
            DoLog("Ready");
#endif

            if (FTestFile != null)
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Left = -32000;
                Top = -32000;
                ShowInTaskbar = false;
                ShowActivated = false;
                ContentRendered += (s, e) => Dispatcher.BeginInvoke(DispatcherPriority.ApplicationIdle,
                    new Action(DoRunTest));
            }
            else
                WindowStartupLocation = WindowStartupLocation.CenterScreen;
        }
```
