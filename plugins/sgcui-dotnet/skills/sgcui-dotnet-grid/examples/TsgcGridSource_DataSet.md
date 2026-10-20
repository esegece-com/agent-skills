# TsgcGridSource_DataSet - Example

From the shipped demo `Grid\DataSetGrid\Program.cs`, trimmed to the parts that touch
`TsgcGridSource_DataSet`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Windows.Forms;
using esegece.sgcGrid;
using esegece.sgcUICore;

        private readonly TsgcGridSource_DataSet GridSource;
        public TFRMDataSetGrid(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcGrid - DataSetGrid: a DataTable bound through TsgcGridSource_DataSet";
            ClientSize = new Size(960, 560);
            StartPosition = FormStartPosition.CenterScreen;

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 70 };
            int vLeft = 12;
            DoAddButton("Prior", ref vLeft, (s, e) => bsProducts.MovePrevious());
            DoAddButton("Next", ref vLeft, (s, e) => bsProducts.MoveNext());
            DoAddButton("Append", ref vLeft, (s, e) => DoAppend());
            DoAddButton("Edit", ref vLeft, (s, e) => DoEdit());
            DoAddButton("Delete", ref vLeft, (s, e) => DoDelete());
            DoAddButton("Save JSON", ref vLeft, (s, e) => DoSaveJSON());
            DoAddButton("Load JSON", ref vLeft, (s, e) => DoLoadJSON());
            DoAddButton("Save CSV", ref vLeft, (s, e) => DoSaveCSV());
            DoAddButton("Load CSV", ref vLeft, (s, e) => DoLoadCSV());
            chkLive = new CheckBox { Text = "Live source", Left = vLeft + 6, Top = 11, Width = 90, Checked = true };
            chkDark = new CheckBox { Text = "Dark", Left = vLeft + 100, Top = 11, Width = 60 };
            lblInfo = new Label { Left = 12, Top = 44, Width = 930, AutoSize = false };
            pnlTop.Controls.AddRange(new Control[] { chkLive, chkDark, lblInfo });

            Grid = new TsgcWinFormsGrid { Dock = DockStyle.Fill };
            Controls.Add(Grid);
            Controls.Add(pnlTop);

            tblProducts = DoCreateDataSet();
            bsProducts = new BindingSource(tblProducts, null);
            GridSource = new TsgcGridSource_DataSet();
            GridSource.AutoColumns = true;
            GridSource.KeyField = "ID";
            GridSource.LiveUpdates = true;
            GridSource.Grid = Grid;
            GridSource.DataSet = tblProducts;
            // the source reads the whole table once, then follows its changes
            GridSource.Active = true;
            DoShowInfo(string.Format("{0} records loaded from the DataTable", Grid.Data.RowCount()));

            bsProducts.PositionChanged += (s, e) => DoRecordChanged();
            Grid.OnSelectionChange += (s, e) => DoGridSelectionChange();
            chkLive.CheckedChanged += (s, e) =>
            {
                // Active true reloads the DataTable into the grid
                GridSource.Active = chkLive.Checked;
                if (chkLive.Checked)
                    DoShowInfo(string.Format("Live source: {0} records from the DataTable", Grid.Data.RowCount()));
            };
            chkDark.CheckedChanged += (s, e) =>
            {
                TsgcUITheme vTheme = chkDark.Checked ? TsgcUITheme.utDark : TsgcUITheme.utLight;
                Grid.Theme = vTheme;
                sgcUICore_Theme_WinForms.sgcUIApplyThemeWinForms(pnlTop, vTheme, true);
            };
            FormClosed += (s, e) => GridSource.Dispose();

            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                Shown += (s, e) => BeginInvoke(new Action(DoRunTest));
            }
        }
```
