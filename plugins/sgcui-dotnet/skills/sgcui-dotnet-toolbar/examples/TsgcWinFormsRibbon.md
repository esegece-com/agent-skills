# TsgcWinFormsRibbon - Example

From the shipped demo `Toolbar\RibbonShell\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsRibbon`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Runtime.InteropServices;
using System.Windows.Forms;
using System.Windows.Input;
using esegece.sgcUICore;
using esegece.sgcToolbar;

        private readonly TsgcWinFormsRibbon Ribbon;
        public TFRMRibbonShell(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcToolbar WinForms - RibbonShell: a text editor with a ribbon";
            ClientSize = new Size(1100, 640);
            StartPosition = FormStartPosition.CenterScreen;

            FSaveCommand = new TDemoCommand(DoSave, () => FModified);
            FUndoCommand = new TDemoCommand(() => memEditor.Undo(), () => memEditor.CanUndo);
            FRedoCommand = new TDemoCommand(() => memEditor.Redo(), () => memEditor.CanRedo);
            FCutCommand = new TDemoCommand(() => memEditor.Cut(), () => memEditor.SelectionLength > 0);
            FCopyCommand = new TDemoCommand(() => memEditor.Copy(), () => memEditor.SelectionLength > 0);
            FPasteCommand = new TDemoCommand(() => memEditor.Paste());

            imgSmall = DoLoadImages("16", 16);
            imgLarge = DoLoadImages("32", 32);

            memEditor = new RichTextBox();
            memEditor.Dock = DockStyle.Fill;
            memEditor.BorderStyle = BorderStyle.None;
            memEditor.AcceptsTab = true;
            memEditor.HideSelection = false;
            memEditor.Font = new Font(FFontName, FFontSize);
            memEditor.Text = "Welcome to RibbonShell.\n\nPress Alt to see the KeyTips, right click an item to " +
                "add it to the quick access toolbar and click File to open the backstage.";
            memEditor.TextChanged += (s, e) => DoSetModified(true);
            memEditor.SelectionChanged += (s, e) => DoRefreshCommands();

            lblStatus = new Label();
            lblStatus.Dock = DockStyle.Bottom;
            lblStatus.Height = 24;
            lblStatus.TextAlign = ContentAlignment.MiddleLeft;
            lblStatus.Padding = new Padding(6, 0, 0, 0);

            pmPaste = new ContextMenuStrip();
            pmPaste.Items.Add("Paste", imgSmall.Images[CS_IMG_PASTE], (s, e) => FPasteCommand.Execute(null));
            pmPaste.Items.Add("Paste as plain text", null, (s, e) => DoPastePlain());
            pmPicture = new ContextMenuStrip();
            pmPicture.Items.Add("Picture from file", imgSmall.Images[CS_IMG_PHOTO], (s, e) => DoInsertPicture("photo.png"));
            pmPicture.Items.Add("Online picture", imgSmall.Images[CS_IMG_PICTURES], (s, e) => DoInsertPicture("online.png"));

            Ribbon = new TsgcWinFormsRibbon();
            Ribbon.Images = imgSmall;
            Ribbon.LargeImages = imgLarge;
            Ribbon.ApplicationButtonCaption = "File";
            DoBuildRibbon();
            Ribbon.OnItemClick = DoItemClick;
            Ribbon.OnGalleryItemClick = DoGalleryItemClick;
            Ribbon.OnDialogLauncherClick = DoLauncherClick;
            Ribbon.OnItemTextChange = DoItemTextChange;
            Ribbon.OnTabChange = s => { FTabChanges++; DoStatus("Tab " + Ribbon.Tabs[Ribbon.ActiveTab].Caption); };
            Ribbon.OnQATChange = s => FQATChanges++;
            Ribbon.OnBackstageCommand = DoBackstageCommand;

            // the backstage pages, selected by the rbkPage commands (PageIndex)
            TsgcWinFormsRibbonBackstagePage oInfo = Ribbon.AddBackstagePage("Info");
            lblInfo = new Label();
            lblInfo.Dock = DockStyle.Fill;
            lblInfo.Padding = new Padding(24);
            lblInfo.Font = new Font("Segoe UI", 11);
            oInfo.Controls.Add(lblInfo);
            TsgcWinFormsRibbonBackstagePage oOptions = Ribbon.AddBackstagePage("Options");
            CheckBox chkWheel = new CheckBox();
            chkWheel.Text = "The mouse wheel changes the ribbon tab";
            chkWheel.AutoSize = true;
            chkWheel.Location = new Point(24, 24);
            chkWheel.Checked = Ribbon.WheelChangesTab;
            chkWheel.CheckedChanged += (s, e) => Ribbon.WheelChangesTab = chkWheel.Checked;
            oOptions.Controls.Add(chkWheel);

            Controls.Add(memEditor);
            Controls.Add(lblStatus);
            Controls.Add(Ribbon);

            // the layout of the previous session (not in the self-check)
            if (FTestFile == null)
                DoLoadLayout();
            FModified = false;
            DoRefreshCommands();
            DoStatus("Ready");

            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                Shown += (s, e) => BeginInvoke(new Action(DoRunTest));
            }
        }

        private static TsgcRibbonTab DoAddTab(TsgcWinFormsRibbon aRibbon, string aCaption, string aKeyTip)
        {
            TsgcRibbonTab oTab = aRibbon.Tabs.Add();
            oTab.Caption = aCaption;
            oTab.KeyTip = aKeyTip;
            return oTab;
        }

        private void DoRunTest()
        {
            try
            {
                Application.DoEvents();
                DoCheck("the ribbon has the Home, Insert, View and the hidden contextual tab",
                    (Ribbon.Tabs.Count == 4) && (Ribbon.ActiveTab == CS_TAB_HOME) && !Ribbon.Tabs[CS_TAB_PICTURE].Visible);
                DoCheck("the QAT holds Save, Undo and Redo", (Ribbon.QuickAccess.Count == 3) &&
                    (Ribbon.QuickAccess[0].ItemName == "Save") && (Ribbon.QuickAccess[2].ItemName == "Redo"));
                DoCheck("Save is disabled while the document has no changes (ICommand)", !DoItem("Save").Enabled);
                DoCheck("Paste and Cut carry their badges", (DoItem("Paste").Badge == "20") &&
                    (DoItem("Cut").Badge == "3") && (DoItem("Cut").BadgeColor == 0xFFDC2626));

                // tab switch by a real click
                DoClick(DoTabRect(CS_TAB_INSERT));
                DoCheck("a click on the Insert tab switches the tab",
                    (Ribbon.ActiveTab == CS_TAB_INSERT) && (FTabChanges == 1));
                DoClick(DoItemRect("DateTime"));
                DoCheck("Date & Time inserts text and enables Save", FModified && DoItem("Save").Enabled);
                pmPicture.Items[0].PerformClick();
                DoCheck("inserting a picture shows the contextual tab",
                    Ribbon.Tabs[CS_TAB_PICTURE].Visible && (Ribbon.ActiveTab == CS_TAB_PICTURE));
                DoClick(DoItemRect("RemovePicture"));
                DoCheck("Remove picture hides the contextual tab", !Ribbon.Tabs[CS_TAB_PICTURE].Visible);
                DoClick(DoItemRect("WordWrap"));
                DoCheck("the Word wrap check box", !DoItem("WordWrap").Down && !memEditor.WordWrap);

                // KeyTips: Alt, H (Home), 1 (Bold)
                DoCheck("Alt shows the KeyTips", Ribbon.KeyTipAltTap() && Ribbon.Model.KeyTipsVisible &&
                    (Ribbon.KeyTipMode == TsgcRibbonKeyTipMode.rkmTabs));
                DoCheck("H selects the Home tab", Ribbon.KeyTipAltChar('H') && (Ribbon.ActiveTab == CS_TAB_HOME) &&
                    (Ribbon.KeyTipMode == TsgcRibbonKeyTipMode.rkmItems));
                DoCheck("1 executes Bold", Ribbon.KeyTipAltChar('1') && DoItem("Bold").Down && memEditor.Font.Bold);
                if (Ribbon.KeyTipMode != TsgcRibbonKeyTipMode.rkmOff)
                    Ribbon.KeyTipAltTap();
                DoCheck("the KeyTips are hidden again", (Ribbon.KeyTipMode == TsgcRibbonKeyTipMode.rkmOff) &&
                    !Ribbon.Model.KeyTipsVisible);

                // gallery and launcher
                Application.DoEvents();
                DoClick(DoItemRect("Italic"));
                DoCheck("a click on Italic", DoItem("Italic").Down && memEditor.Font.Italic);
                DoCheck("the Font group has a dialog launcher", DoItem("Bold").Group.ShowDialogLauncher);
                DoClick(DoItem("Bol
// ... trimmed
```
