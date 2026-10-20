# TsgcPivotGridAIQuery - Example

From the shipped demo `PivotGrid\AskYourPivot\Program.cs`, trimmed to the parts that touch
`TsgcPivotGridAIQuery`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Threading.Tasks;
using System.Windows.Forms;
using esegece.sgcPivotGrid;
using esegece.sgcWebSockets;

        private readonly TsgcPivotGridAIQuery Query = new TsgcPivotGridAIQuery();
        private TsgcPivotGridAIQuery FQuery;
        public TFRMAskYourPivot(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcPivotGrid - AskYourPivot: ask an AI provider for the pivot layout";
            ClientSize = new Size(1000, 640);
            StartPosition = FormStartPosition.CenterScreen;
            Panel pnlTop = new Panel { Dock = DockStyle.Top, Height = 116 };
            cbProvider.Items.AddRange(CS_PROVIDERS);
            cbExamples.Items.AddRange(CS_EXAMPLES);
            pnlTop.Controls.AddRange(new Control[] { cbProvider, txtModel, txtApiKey, cbExamples, txtQuestion, btnAsk,
                btnUndo, btnPrompt, lblExplanation, lblLayout });
            Controls.Add(Grid);
            Controls.Add(memPrompt);
            Controls.Add(pnlTop);
            DoLoadSales();
            DoCreateLayout();
            DoShowLayout();
#if !SGC_COMMUNITY
            Query.Chat = Chat;
            Query.PivotGrid = Grid;
            Query.OnApplied = (s) => DoApplied();
            // the layout is unchanged when the answer is rejected
            Query.OnError = (s, aError) => lblExplanation.Text = "Error: " + aError;
            FQuery = Query;
            cbProvider.SelectedIndexChanged += (s, e) => DoProviderChange();
            cbProvider.SelectedIndex = (int)TsgcAIChatProvider.aicpOpenAI;
            btnAsk.Click += async (s, e) => await DoAsk(txtQuestion.Text);
            btnUndo.Click += (s, e) => DoUndo();
            btnPrompt.Click += (s, e) => DoTogglePrompt();
            cbExamples.SelectedIndexChanged += async (s, e) =>
            {
                // an example question: copy it to the edit and ask it
                if (cbExamples.SelectedIndex < 0)
                    return;
                txtQuestion.Text = (string)cbExamples.SelectedItem;
                await DoAsk(txtQuestion.Text);
            };
            FormClosed += (s, e) =>
            {
                Query.Dispose();
                if (FCanned != null)
                    FCanned.Dispose();
                Chat.Dispose();
            };
            if (FTestFile == null)
                DoKeyHint();
#else
            foreach (Control oControl in pnlTop.Controls)
                oControl.Enabled = oControl is Label;
            lblExplanation.Text = "Community edition: TsgcPivotGridAIQuery (esegece.sgcPivotGrid.sgcWebSockets) needs the Registered edition";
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
