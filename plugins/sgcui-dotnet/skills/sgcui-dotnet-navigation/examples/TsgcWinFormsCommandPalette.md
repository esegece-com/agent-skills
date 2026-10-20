# TsgcWinFormsCommandPalette - Example

From the shipped demo `Navigation\DockingShell\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsCommandPalette`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcNavigation;
using esegece.sgcUICore;

        private readonly TsgcWinFormsCommandPalette Palette;
        public TFRMDockingShell(string aTestFile)
        {
            FTestFile = aTestFile;
            FLayoutFile = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, CS_LAYOUT_FILE);
            Text = "sgcNavigation DockingShell: docking manager, documents, auto hide and command palette";
            ClientSize = new Size(1100, 680);
            StartPosition = FormStartPosition.CenterScreen;
            Font = new Font("Segoe UI", 9f);

            // the tool bar
            pnlTop = new Panel { Dock = DockStyle.Top, Height = 36 };
            btnNew = new Button { Text = "New document", Left = 8, Top = 6, Width = 110, Height = 25 };
            btnNew.Click += (s, e) => DoNewDocument();
            btnClose = new Button { Text = "Close document", Left = 124, Top = 6, Width = 110, Height = 25 };
            btnClose.Click += (s, e) => DoCloseDocument();
            btnPalette = new Button { Text = "Commands (Ctrl+Shift+P)", Left = 240, Top = 6, Width = 170, Height = 25 };
            btnPalette.Click += (s, e) => Palette.Show();
            btnReset = new Button { Text = "Reset layout", Left = 416, Top = 6, Width = 110, Height = 25 };
            btnReset.Click += (s, e) => DoResetLayout();
            chkDark = new CheckBox { Text = "Dark theme", Left = 540, Top = 9, Width = 120 };
            chkDark.CheckedChanged += (s, e) => DoApplyTheme(chkDark.Checked ? TsgcUITheme.utDark : TsgcUITheme.utLight);
            lblStatus = new Label { Text = "No document", Left = 670, Top = 11, Width = 400, Height = 20, AutoSize = false };
            pnlTop.Controls.Add(btnNew);
            pnlTop.Controls.Add(btnClose);
            pnlTop.Controls.Add(btnPalette);
            pnlTop.Controls.Add(btnReset);
            pnlTop.Controls.Add(chkDark);
            pnlTop.Controls.Add(lblStatus);

            // the content of the tool panels: the Explorer tree
            pnlExplorer = new Panel { Size = new Size(230, 400) };
            Nav = new TsgcWinFormsNavigationBar();
            Nav.Dock = DockStyle.Fill;
            Nav.Mode = TsgcNavigationMode.nbmTree;
            Nav.ExpandedWidth = 230;
            Nav.FilterMode = TsgcNavigationFilterMode.nfmFuzzy;
            Nav.ShowSearch = true;
            Nav.SearchPlaceholder = "Search files";
            DoBuildTree();
            Nav.OnSelectionChange = NavSelectionChange;
            pnlExplorer.Controls.Add(Nav);

            // the Properties: the active panel and the options of the active document
            pnlProperties = new Panel { Size = new Size(250, 400), Padding = new Padding(10) };
            lblProps = new Label { Text = "Active panel: none", Dock = DockStyle.Top, Height = 54, AutoSize = false };
            chkPinned = new CheckBox { Text = "Pinned document", Left = 10, Top = 70, Width = 230, Height = 20 };
            chkPinned.Anchor = AnchorStyles.Left | AnchorStyles.Top | AnchorStyles.Right;
            chkPinned.CheckedChanged += (s, e) => DoPinnedChanged();
            chkModified = new CheckBox { Text = "Modified document", Left = 10, Top = 96, Width = 230, Height = 20 };
            chkModified.Anchor = AnchorStyles.Left | AnchorStyles.Top | AnchorStyles.Right;
            chkModified.CheckedChanged += (s, e) => DoModifiedChanged();
            lblHint = new Label { Dock = DockStyle.Bottom, Height = 64, AutoSize = false };
            lblHint.Text = "Drag a caption or a tab to the guides to dock it somewhere else, or drop it away from " +
                "the guides to float it. The pin button auto hides a tool panel.";
            pnlProperties.Controls.Add(chkModified);
            pnlProperties.Controls.Add(chkPinned);
            pnlProperties.Controls.Add(lblHint);
            pnlProperties.Controls.Add(lblProps);

            // the Output: the events of the dock manager
            memOutput = new TextBox
            {
                Multiline = true,
                ReadOnly = true,
                BorderStyle = BorderStyle.None,
                ScrollBars = ScrollBars.Vertical,
                Font = new Font("Consolas", 9f)
            };

            // the two documents of the form
            memMain = DoCreateMemo("main.pas", "program main;", "", "uses", "  Forms,", "  about in 'about.pas';", "",
                "begin", "  Application.Initialize;", "  Application.Run;", "end.");
            memAbout = DoCreateMemo("about.pas", "unit about;", "", "interface", "", "procedure ShowAbout;", "",
                "implementation", "", "uses", "  Dialogs;", "", "procedure ShowAbout;", "begin",
                "  ShowMessage('DockingShell, a sgcNavigation demo');", "end;", "", "end.");

            // the dock manager: three tool panels and two documents with their content
            DockManager = new TsgcWinFormsDockManager();
            DockManager.DocumentShowNewButton = true;
            DockManager.Panels.BeginUpdate();
            try
            {
                DoAddPanel("Explorer", "The files of the project", TsgcDockPanelKind.dpkTool, TsgcDockPlacement.dplLeft,
                    240, pnlExplorer);
                DoAddPanel("Properties", "The active panel and document", TsgcDockPanelKind.dpkTool,
                    TsgcDockPlacement.dplRight, 260, pnlProperties);
                DoAddPanel("Output", "The events of the dock manager", TsgcDockPanelKind.dpkTool,
                    TsgcDockPlacement.dplBottom, 180, memOutput);
                DoAddPanel("main.pas", "", TsgcDockPanelKind.dpkDocument, TsgcDockPlacement.dplDocument, 0,
                    memMain).Pinned = true;
                DoAddPanel("about.pas", "", TsgcDockPanelKind.dpkDocument, TsgcDockPlacement.dplDocument, 0, memAbout);
            }
            finally
            {
                DockManager.Panels.EndUpdate();
            }
            DockManager.OnPanelClose = DockPanelClose;
            DockManager.OnPanelStateChange = DockPanelStateChange;
            DockManager.OnActivePanelChange = s => DoUpdateProperties();
            DockManager.OnActiveDocumentChange = DockActiveDocumentChange;
            DockManager.OnRestorePanel = DockRestorePanel;
            // the new tab button of the document area
            DockManager.OnNewDocument = (s, aPanel) => DoNewDocument();

            Controls.Add(DockManager);
            Controls.Add(pnlTop);

            // the palette: the Window commands of the dock manager and the files of the tree
            Palette = new TsgcWinFormsCommandPalette();
            Palette.OwnerForm = this;
            Palette.Sources.AddSource(DockManager);
            Palette.Sources.AddSource(Nav);
            Palette.Placeholder = "Type a panel, a document or a file";
            Palette.OnExecute = (s, aInfo) => lblStatus.Text = "Command: " + aInfo.Caption;

            // the Output panel starts auto hidden at the bottom edge
            DockManager.Model.SetAutoHide(DockManager.Model.FindPanel("Output"), true);
            // the initial layout, used by Reset layout
            FDefaultLayout = DockManager.SaveLayout();
            // the layout of the last session (never in the self test)
            if ((FTestFile == null) && File.Exists(FLayoutFile))
                if (!DockManager.LoadLayoutFromFile(FLayoutFile))
                    DoLog("The saved layout could not be read, the initial layout is used");
            DoApplyTheme(TsgcUITheme.utLight);
            DoUpdateProperties();
            DoLog("Ready");

            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                Shown += (s, e) => BeginInvoke(new Action(DoRunTest));
            }
        }
```
