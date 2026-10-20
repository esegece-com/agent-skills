# TsgcGridAIQuery - Example

From the shipped demo `Grid\AskYourGrid\Program.cs`, trimmed to the parts that touch
`TsgcGridAIQuery`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Windows.Forms;
using esegece.sgcGrid;
using esegece.sgcUICore;

        private readonly TsgcGridAIQuery GridQuery;
        public TFRMAskYourGrid(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcGrid - AskYourGrid: ask the grid a question";
            ClientSize = new Size(900, 600);
            StartPosition = FormStartPosition.CenterScreen;

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 100 };
            txtQuestion = new TextBox { Left = 12, Top = 10, Width = 560, Text = CS_EXAMPLES[0] };
            btnAsk = new Button { Text = "Ask", Left = 580, Top = 8, Width = 70 };
            btnReset = new Button { Text = "Reset", Left = 656, Top = 8, Width = 70 };
            chkDark = new CheckBox { Text = "Dark", Left = 740, Top = 11, Width = 60 };
            cbExamples = new ComboBox { Left = 12, Top = 40, Width = 560, DropDownStyle = ComboBoxStyle.DropDownList };
            cbExamples.Items.AddRange(CS_EXAMPLES);
            lblRows = new Label { Left = 580, Top = 44, Width = 300, AutoSize = false };
            lblExplanation = new Label { Left = 12, Top = 72, Width = 870, AutoSize = false };
            pnlTop.Controls.AddRange(new Control[] { txtQuestion, btnAsk, btnReset, chkDark, cbExamples, lblRows,
                lblExplanation });

            Grid = new TsgcWinFormsGrid { Dock = DockStyle.Fill };
            Grid.Columns.Add("symbol", "Symbol");
            Grid.Columns.Add("sector", "Sector");
            Grid.Columns.Add("price", "Price", TsgcGridDataType.gdtFloat).DisplayFormat = "#,##0.00";
            Grid.Columns.Add("change", "Change", TsgcGridDataType.gdtFloat).DisplayFormat = "+0.00;-0.00;0.00";
            Grid.Columns.Add("volume", "Volume", TsgcGridDataType.gdtInteger).DisplayFormat = "#,##0";
            Controls.Add(Grid);
            Controls.Add(pnlTop);

#if !SGC_COMMUNITY
            // no Assistant: the rule-based parser answers, without any network call
            GridQuery = new TsgcGridAIQuery();
            GridQuery.Grid = Grid;
            GridQuery.OnError = (s, aError) => lblExplanation.Text = "Error: " + aError;
            btnAsk.Click += (s, e) => DoAsk(txtQuestion.Text);
            btnReset.Click += (s, e) => DoReset();
            cbExamples.SelectedIndexChanged += (s, e) =>
            {
                // an example question: copy it to the edit and ask it
                if (cbExamples.SelectedIndex < 0)
                    return;
                txtQuestion.Text = (string)cbExamples.SelectedItem;
                DoAsk(txtQuestion.Text);
            };
            FormClosed += (s, e) => GridQuery.Dispose();
            lblExplanation.Text = "Type a question or pick an example";
#else
            btnAsk.Enabled = false;
            btnReset.Enabled = false;
            cbExamples.Enabled = false;
            lblExplanation.Text = "Community edition: TsgcGridAIQuery (esegece.sgcGrid.sgcHTML) needs the Registered edition";
#endif
            chkDark.CheckedChanged += (s, e) =>
            {
                TsgcUITheme vTheme = chkDark.Checked ? TsgcUITheme.utDark : TsgcUITheme.utLight;
                Grid.Theme = vTheme;
                sgcUICore_Theme_WinForms.sgcUIApplyThemeWinForms(pnlTop, vTheme, true);
            };

            DoLoadRows();
            DoShowResult();
            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                Shown += (s, e) => BeginInvoke(new Action(DoRunTest));
            }
        }
```
