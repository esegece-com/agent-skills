# TsgcWinFormsNavigationBar - Example

From the shipped demo `Navigation\Accordion\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsNavigationBar`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Runtime.InteropServices;
using System.Windows.Forms;
using System.Windows.Input;
using esegece.sgcNavigation;
using esegece.sgcUICore;

        private readonly TsgcWinFormsNavigationBar Nav;
        public TFRMAccordion(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcNavigation - Accordion: groups, multi expand and command links";
            ClientSize = new Size(820, 560);
            StartPosition = FormStartPosition.CenterScreen;

            Nav = new TsgcWinFormsNavigationBar();
            Nav.Dock = DockStyle.Left;
            Nav.Mode = TsgcNavigationMode.nbmAccordion;
            Nav.ExpandedWidth = 240;
            Nav.AllowMultiExpand = false;
            Nav.Items.BeginUpdate();
            try
            {
                Nav.Items.AddItem("Sales", "", true);
                Nav.Items.AddItem("Orders", "O").Hint = "Open orders";
                DoLink(Nav.Items.AddItem("New order", "+"), () => DoLog("Command executed: New order"));
                TsgcNavigationItem oItem = Nav.Items.AddItem("Customers", "C");
                oItem.Badge = "3";
                oItem.Hint = "Three new customers";
                Nav.Items.AddItem("Inventory", "", true).Expanded = false;
                Nav.Items.AddItem("Products", "P");
#if !SGC_COMMUNITY
                cmdExport = DoLink(Nav.Items.AddItem("Export", "E"), DoExport);
#else
                DoLink(Nav.Items.AddItem("Export", "E"), DoExport);
#endif
                Nav.Items.AddItem("Admin", "", true).Expanded = false;
                Nav.Items.AddItem("Users", "U");
                DoLink(Nav.Items.AddItem("Audit log", "A"), () => DoLog("Command executed: Audit log"));
            }
            finally
            {
                Nav.Items.EndUpdate();
            }
            Nav.OnItemClick = NavItemClick;

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 81 };
            lblTheme = new Label { Text = "Theme:", Left = 12, Top = 14, AutoSize = true };
            cbTheme = new ComboBox { Left = 60, Top = 10, Width = 105, DropDownStyle = ComboBoxStyle.DropDownList };
            cbTheme.Items.Add("Light");
            cbTheme.Items.Add("Dark");
            cbTheme.SelectedIndex = 0;
            cbTheme.SelectedIndexChanged += (s, e) => DoApplyTheme(cbTheme.SelectedIndex == 1 ? TsgcUITheme.utDark : TsgcUITheme.utLight);
            chkMultiExpand = new CheckBox { Text = "Allow multi expand", Left = 190, Top = 12, Width = 160 };
            chkMultiExpand.Checked = Nav.AllowMultiExpand;
            // False: expanding a group collapses the other groups
            chkMultiExpand.CheckedChanged += (s, e) => Nav.AllowMultiExpand = chkMultiExpand.Checked;
            chkExportEnabled = new CheckBox { Text = "Export command enabled", Left = 12, Top = 46, Width = 170, Checked = true };
            chkExportEnabled.CheckedChanged += (s, e) => DoSetExportEnabled(chkExportEnabled.Checked);
            btnRename = new Button { Text = "Rename the Export item", Left = 190, Top = 42, Width = 170, Height = 25 };
            btnRename.Click += (s, e) => DoRename();
            pnlTop.Controls.Add(lblTheme);
            pnlTop.Controls.Add(cbTheme);
            pnlTop.Controls.Add(chkMultiExpand);
            pnlTop.Controls.Add(chkExportEnabled);
            pnlTop.Controls.Add(btnRename);

            memLog = new TextBox { Dock = DockStyle.Fill, Multiline = true, ReadOnly = true, ScrollBars = ScrollBars.Vertical };

            Controls.Add(memLog);
            Controls.Add(pnlTop);
            Controls.Add(Nav);
            DoLog("Click a group header to expand or collapse it");

            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                Shown += (s, e) => BeginInvoke(new Action(DoRunTest));
            }
        }
```
