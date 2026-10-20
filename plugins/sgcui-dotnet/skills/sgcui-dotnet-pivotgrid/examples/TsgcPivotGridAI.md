# TsgcPivotGridAI - Example

From the shipped demo `PivotGrid\SalesPivot\Program.cs`, trimmed to the parts that touch
`TsgcPivotGridAI`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Threading.Tasks;
using System.Windows.Forms;
using esegece.sgcPivotGrid;
using esegece.sgcUICore;

        private readonly TsgcPivotGridAI PivotAI;
        public TFRMSalesPivot(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcPivotGrid - SalesPivot: 100,000 sales rows by region, country and date";
            ClientSize = new Size(1200, 700);
            StartPosition = FormStartPosition.CenterScreen;

            pnlTop = new Panel { Dock = DockStyle.Top, Height = 64 };
            btnExpandCols = new Button { Text = "Expand columns", Left = 12, Top = 8, Width = 110 };
            btnCollapseCols = new Button { Text = "Collapse columns", Left = 126, Top = 8, Width = 110 };
            btnExpandRows = new Button { Text = "Expand rows", Left = 240, Top = 8, Width = 100 };
            btnCollapseRows = new Button { Text = "Collapse rows", Left = 344, Top = 8, Width = 100 };
            chkSortByValue = new CheckBox { Text = "Sort by value", Left = 458, Top = 11, Width = 104, Checked = true };
            chkColorScale = new CheckBox { Text = "Colour scale", Left = 566, Top = 11, Width = 100, Checked = true };
            btnCSV = new Button { Text = "CSV", Left = 676, Top = 8, Width = 60 };
            btnHTML = new Button { Text = "HTML", Left = 740, Top = 8, Width = 60 };
            btnPNG = new Button { Text = "PNG", Left = 804, Top = 8, Width = 60 };
            lblInfo = new Label { Left = 12, Top = 40, Width = 1170, AutoSize = false };
            pnlTop.Controls.AddRange(new Control[] { btnExpandCols, btnCollapseCols, btnExpandRows, btnCollapseRows,
                chkSortByValue, chkColorScale, btnCSV, btnHTML, btnPNG, lblInfo });

            Grid = new TsgcWinFormsPivotGrid { Dock = DockStyle.Fill };
            FieldList = new TsgcWinFormsPivotFieldList { Dock = DockStyle.Right, Width = 260 };
            // the AI query bar: PivotAI asks the canned provider, which answers the
            // suggestions of the bar on the machine
            CannedProvider = new TsgcUIAIEventProvider();
            CannedProvider.OnRequest += CannedProviderRequest;
            PivotAI = new TsgcPivotGridAI { PivotGrid = Grid, Provider = CannedProvider };
            PivotAI.OnQueryStateChanged += PivotAIQueryStateChanged;
            QueryBar = new TsgcWinFormsAIQueryBar
            {
                Dock = DockStyle.Top,
                Target = PivotAI,
                TextPrompt = "Ask the pivot, for example: " + TSalesPivotCanned.CS_QUESTION_TOP
            };
            foreach (string vSuggestion in TSalesPivotCanned.CS_SUGGESTIONS)
                QueryBar.Suggestions.Add(vSuggestion);

            Controls.Add(Grid);
            Controls.Add(FieldList);
            Controls.Add(QueryBar);
            Controls.Add(pnlTop);

            FModel = new TSalesPivotModel(Grid.Pivot);
            FModel.CreateLayout(Grid.FormatRules);
            FModel.LoadSales();
            // the field list edits the layout of the engine behind the grid
            FieldList.PivotGrid = Grid;
            DoShowInfo();

            btnExpandCols.Click += (s, e) => ClickExpandCols();
            btnCollapseCols.Click += (s, e) => ClickCollapseCols();
            btnExpandRows.Click += (s, e) => ClickExpandRows();
            btnCollapseRows.Click += (s, e) => ClickCollapseRows();
            chkSortByValue.CheckedChanged += (s, e) => FModel.SetSortByValue(chkSortByValue.Checked);
            chkColorScale.CheckedChanged += (s, e) => DoColorScale(chkColorScale.Checked);
            btnCSV.Click += (s, e) => ClickCSV();
            btnHTML.Click += (s, e) => ClickHTML();
            btnPNG.Click += (s, e) => ClickPNG();
            Grid.OnExpandChange = (s, aAxis, aItem) => DoShowInfo();
            FormClosed += (s, e) => PivotAI.Dispose();

            if (FTestFile != null)
            {
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                Shown += (s, e) => BeginInvoke(new Action(DoRunTest));
            }
        }

        private async Task<int> DoRunBarChecks(List<string> aLines)
        {
            int vFailed = 0;
            Action<string, bool> DoCheck = (aName, aPassed) =>
            {
                aLines.Add((aPassed ? "PASS " : "FAIL ") + aName);
                if (!aPassed)
                    vFailed++;
            };
            try
            {
                DoCheck("the query bar drives TsgcPivotGridAI on the grid",
                    (QueryBar.Target == PivotAI) && (PivotAI.PivotGrid == Grid));
                DoCheck("PivotAI asks the canned provider", PivotAI.Provider == CannedProvider);
                DoCheck("the box of the bar holds the text prompt of the form",
                    QueryBar.TextPrompt.IndexOf("for example", StringComparison.Ordinal) >= 0);
                DoCheck("the query bar lists the 5 canned suggestions", QueryBar.Suggestions.Count == 5);
                DoCheck("nothing to undo before the first answer", !PivotAI.CanUndo);
                // suggestion 1: online sales by region and quarter
                DoCheck("suggestion 1 is answered", await DoBarAsk(QueryBar.Suggestions[0]));
                DoCheck("suggestion 1 puts Region on the rows and filters Channel",
                    (DoFieldName(TsgcPivotArea.pvaRow, 0) == "Region") && (DoFieldName(TsgcPivotArea.pvaRow, 1) == "") &&
                    (DoFieldName(TsgcPivotArea.pvaFilter, 0) == "Channel"));
                DoCheck("suggestion 1 totals the online sales", DoSame(FModel.GrandTotal(), FModel.OnlineSales));
                DoCheck("the bar shows the explanation of the answer",
                    QueryBar.Explanation == "Online sales by region, by year and quarter.");
                DoCheck("the values of an answer get a number format",
                    Grid.Pivot.Fields.FieldAt(TsgcPivotArea.pvaData, 0).DisplayFormat == "#,##0.##");
                DoCheck("the sort check box finds the new Region field",
                    (FModel.RegionField != null) && (FModel.ChannelField != null));
#if SGC_COMMUNITY
                // Community: Undo and the top N filter are Registered features
                DoCheck("Community: no Undo after an answer", !PivotAI.CanUndo);
#else
                DoCheck("Undo is possible after an answer", PivotAI.CanUndo);
#endif
                // suggestion 2: top 3 countries by sales
                DoCheck("suggestion 2 is answered", await DoBarAsk(QueryBar.Suggestions[1]));
#if SGC_COMMUNITY
                DoCheck("Community: suggestion 2 lists every country (no top N filter)",
                    (DoFieldName(TsgcPivotArea.pvaRow, 0) == "Country") &&
                    (DoTopLevelRows() == TSalesPivotModel.CS_COUNTRIES.Length));
#else
                DoCheck("suggestion 2 shows the top 3 countries and Others",
                    (DoFieldName(TsgcPivotArea.pvaRow, 0) == "Country") && (DoTopLevelRows() == 4));
#endif
                DoCheck("suggestion 2 keeps every sale in the total", DoSame(FModel.GrandTotal(), FModel.TotalSales));
                DoCheck("without Region on the rows the sort check box has no field", FModel.RegionField == null);
                chkSortByValue.Checked = false;
                chkSortByValue.Checked = true;
                // Undo goes back to the layout of suggestion 1
                QueryBar.Undo();
                await Task.Delay(30);
#if SGC_COMMUNITY
                DoCheck("Community: Undo keeps the layout of suggestion 2",
                    DoFieldName(TsgcPivotArea.pvaRow, 0) == "Country");
#else
                DoCheck("Undo restores the layout of suggestion 1",
                    (DoFieldName(TsgcPivotArea.pvaRow, 0) == "Region") &&
                    (DoFieldName(TsgcPivotArea.pvaFilter, 0) == "Channel"));
      
// ... trimmed
```
