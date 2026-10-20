# TsgcWinFormsPivotFieldList - Example

From the shipped demo `PivotGrid\AdvancedPivot\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsPivotFieldList`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Windows.Forms;
using esegece.sgcPivotGrid;

        private readonly TsgcWinFormsPivotFieldList FieldList;
        public TFRMAdvancedPivot(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcPivotGrid - AdvancedPivot: calculated fields and items, show values as, Top N, layout, XLSX";
            ClientSize = new Size(1100, 680);
            StartPosition = FormStartPosition.CenterScreen;

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 64 };
            lblShowAs = new Label { Text = "Show values as", Left = 12, Top = 12, Width = 90 };
            cboShowAs = new ComboBox { Left = 104, Top = 9, Width = 170, DropDownStyle = ComboBoxStyle.DropDownList };
            lblTopN = new Label { Text = "Products", Left = 286, Top = 12, Width = 56 };
            cboTopN = new ComboBox { Left = 344, Top = 9, Width = 80, DropDownStyle = ComboBoxStyle.DropDownList };
            chkOthers = new CheckBox { Text = "Others", Left = 432, Top = 10, Width = 64 };
            btnSave = new Button { Text = "Save layout", Left = 504, Top = 8, Width = 90 };
            btnLoad = new Button { Text = "Load layout", Left = 598, Top = 8, Width = 90 };
            btnClear = new Button { Text = "Clear layout", Left = 692, Top = 8, Width = 90 };
            btnExportXLSX = new Button { Text = "Export XLSX", Left = 786, Top = 8, Width = 90 };
            lblInfo = new Label { Left = 12, Top = 40, Width = 1076, AutoSize = false };
            pnlTop.Controls.AddRange(new Control[] { lblShowAs, cboShowAs, lblTopN, cboTopN, chkOthers, btnSave,
                btnLoad, btnClear, btnExportXLSX, lblInfo });
            Grid = new TsgcWinFormsPivotGrid { Dock = DockStyle.Fill };
            FieldList = new TsgcWinFormsPivotFieldList { Dock = DockStyle.Left, Width = 240 };
            FieldList.PivotGrid = Grid;
            Controls.Add(Grid);
            Controls.Add(new Splitter { Dock = DockStyle.Left });
            Controls.Add(FieldList);
            Controls.Add(pnlTop);

            cboShowAs.Items.AddRange(new object[] { "Value", "% of row", "% of column", "% of grand total",
                "Running total by year", "Difference from last year", "Rank among products" });
            cboTopN.Items.AddRange(new object[] { "All", "Top 5", "Top 10" });

#if !SGC_COMMUNITY
            // the layout first, as a user would define it: the calculated field
            // waits for its columns and is computed when the data is loaded
            DoCreateLayout();
            DoLoadData();
            DoSyncControls();
            cboShowAs.SelectedIndexChanged += (s, e) => { if (!FSyncing) DoApplyShowAs(); };
            cboTopN.SelectedIndexChanged += (s, e) => { if (!FSyncing) DoApplyTopN(); };
            chkOthers.CheckedChanged += (s, e) => { if (!FSyncing) DoApplyTopN(); };
            btnSave.Click += (s, e) => DoSave();
            btnLoad.Click += (s, e) => DoLoad();
            btnClear.Click += (s, e) => DoClear();
            btnExportXLSX.Click += (s, e) => DoExportXLSX();
#else
            // the Community edition: the plain pivot, the advanced controls are
            // disabled and the label explains the limit
            DoCreateCommunityLayout();
            DoLoadData();
            foreach (Control vControl in new Control[] { cboShowAs, cboTopN, chkOthers, btnSave, btnLoad, btnClear,
                btnExportXLSX })
                vControl.Enabled = false;
            lblInfo.Text = "Community edition: calculated fields and items, show values as, Top N with Others, " +
                "layout persistence and XLSX export need the Registered edition";
#endif

            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                Shown += (s, e) => BeginInvoke(new Action(DoRunTest));
            }
        }
```
