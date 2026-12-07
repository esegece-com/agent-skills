# TsgcWinFormsRibbon - Example

From the shipped demo `Toolbar\RibbonForm\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsRibbon`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcUICore;
using esegece.sgcToolbar;

        private readonly TsgcWinFormsRibbon Ribbon;
        private readonly TsgcWinFormsRibbonForm RibbonForm;
        public TFRMRibbonForm()
        {
            ClientSize = new Size(1000, 600);
            StartPosition = FormStartPosition.CenterScreen;

            imgSmall = DoLoadImages("16", 16);
            imgLarge = DoLoadImages("32", 32);

            memEditor = new RichTextBox();
            memEditor.Dock = DockStyle.Fill;
            memEditor.BorderStyle = BorderStyle.None;
            memEditor.AcceptsTab = true;
            memEditor.HideSelection = false;
            memEditor.Font = new Font("Segoe UI", 11);
            memEditor.Text = "Welcome to RibbonForm.\n\nSave, Undo and Redo sit in the title bar, next to the " +
                "centred caption. Open the View tab to move them below the ribbon, to turn the themed frame " +
                "off or to switch the theme.";
            memEditor.TextChanged += (s, e) => DoSetModified(memEditor.Text != FSavedText);

            lblStatus = new Label();
            lblStatus.Dock = DockStyle.Bottom;
            lblStatus.Height = 24;
            lblStatus.TextAlign = ContentAlignment.MiddleLeft;
            lblStatus.Padding = new Padding(6, 0, 0, 0);

            Ribbon = new TsgcWinFormsRibbon();
            Ribbon.Images = imgSmall;
            Ribbon.LargeImages = imgLarge;
            Ribbon.ApplicationButtonCaption = "File";
            DoBuildRibbon();
            Ribbon.OnItemClick = DoItemClick;
            Ribbon.OnBackstageCommand = DoBackstageCommand;

            Controls.Add(memEditor);
            Controls.Add(lblStatus);
            Controls.Add(Ribbon);

            // the themed window frame: the QAT of the ribbon goes in the title bar,
            // the caption is centred right of it (CaptionAlignment fcaCenter)
            RibbonForm = new TsgcWinFormsRibbonForm(this);
            RibbonForm.Ribbon = Ribbon;

            DoSetTheme("Light");
            FSavedText = memEditor.Text;
            DoSetModified(false);
        }
```
