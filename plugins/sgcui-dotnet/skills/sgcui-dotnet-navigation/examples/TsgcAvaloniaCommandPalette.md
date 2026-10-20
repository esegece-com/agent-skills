# TsgcAvaloniaCommandPalette - Example

From the shipped demo `Navigation\DockingShellAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaCommandPalette`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Input;
using Avalonia.Interactivity;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcNavigation;
using esegece.sgcUICore;

        private readonly TsgcAvaloniaCommandPalette Palette;
        public TFRMDockingShell(string aTestFile)
        {
            FTestFile = aTestFile;
            Title = "sgcNavigation Avalonia - DockingShell: docking manager, documents, auto hide and command palette";
            Width = 1100;
            Height = 720;

            StackPanel pnlTop = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(8, 4), Spacing = 6 };
            btnNew = new Button { Content = "New document" };
            btnClose = new Button { Content = "Close document" };
            btnPalette = new Button { Content = "Commands (Ctrl+Shift+P)" };
            btnReset = new Button { Content = "Reset layout" };
            chkDark = new CheckBox { Content = "Dark theme", Margin = new Thickness(6, 0, 10, 0) };
            chkDark.IsCheckedChanged += (s, e) => DoApplyTheme(chkDark.IsChecked == true ? TsgcUITheme.utDark : TsgcUITheme.utLight);
            lblStatus = new TextBlock { Text = "No document", VerticalAlignment = VerticalAlignment.Center };
            pnlTop.Children.Add(btnNew);
            pnlTop.Children.Add(btnClose);
            pnlTop.Children.Add(btnPalette);
            pnlTop.Children.Add(btnReset);
            pnlTop.Children.Add(chkDark);
            pnlTop.Children.Add(lblStatus);
            DockPanel pnlRoot = new DockPanel();
            DockPanel.SetDock(pnlTop, Avalonia.Controls.Dock.Top);
            pnlRoot.Children.Add(pnlTop);

            // the Explorer tree: tree mode, fuzzy search row on top
            Nav = new TsgcAvaloniaNavigationBar();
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
            chkPinned = new CheckBox { Content = "Pinned document" };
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
            DockPanel.SetDock(lblProps, Avalonia.Controls.Dock.Top);
            DockPanel.SetDock(chkPinned, Avalonia.Controls.Dock.Top);
            DockPanel.SetDock(chkModified, Avalonia.Controls.Dock.Top);
            DockPanel.SetDock(lblHint, Avalonia.Controls.Dock.Bottom);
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
                FontFamily = new FontFamily("Consolas, Menlo, DejaVu Sans Mono, monospace"),
                FontSize = 12
            };

            // the dock manager: three tool panels and two documents, placed once
            Dock = new TsgcAvaloniaDockManager();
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
            pnlRoot.Children.Add(Dock);
            Content = pnlRoot;

            // the palette: the Window commands of the dock manager and the files of the tree
            Palette = new TsgcAvaloniaCommandPalette();
            Palette.Owner = this;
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
            // the layout of the last session once the window is open (LoadLayout
            // clamps the floats to the screens then), never in the self test
            if (FTestFile == null)
                Opened += (s, e) => DoLoadSavedLayout();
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
            DockPanel.SetDock(Nav, Avalonia.Controls.Dock.Left);
            pnlRoot.Children.Add(Nav);
            pnlRoot.Children.Add(lblNote);
            Content = pnlRoot;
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
              
// ... trimmed
```
