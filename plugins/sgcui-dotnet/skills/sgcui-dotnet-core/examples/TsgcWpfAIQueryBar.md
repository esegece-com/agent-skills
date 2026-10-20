# TsgcWpfAIQueryBar - Example

From the shipped demo `Grid\FilterAndFindWpf\Program.cs`, trimmed to the parts that touch
`TsgcWpfAIQueryBar`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Runtime.InteropServices;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Threading;
using esegece.sgcGrid;
using esegece.sgcUICore;
using FilterAndFindDemo;

        private readonly TsgcWpfAIQueryBar QueryBar;
        public TFRMFilterAndFind(string aTestFile)
        {
            FTestFile = aTestFile;
            Title = "sgcGrid WPF - FilterAndFind: 100,000 sales rows filtered and searched";
            Width = 1100;
            Height = 660;

            Grid = new TFilterAndFindGrid();
            StackPanel oBar = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(8) };
            chkFilterButtons = DoCheckBox(oBar, "Filter buttons", v => Grid.ShowFilterButtons = v);
            chkFilterRow = DoCheckBox(oBar, "Filter row", v => Grid.ShowFilterRow = v);
            chkFindPanel = DoCheckBox(oBar, "Find panel", v =>
            {
                Grid.ShowFindPanel = v;
                if (v)
                    Grid.Focus();
            });
            chkOnlyMatches = DoCheckBox(oBar, "Only matches", v => Grid.FindOnlyMatches = v);
            // one check per column, a check shows or hides the column at once
            btnColumns = DoButton(oBar, "Columns", (s, e) => Grid.ShowColumnChooser());
            btnBestFit = DoButton(oBar, "Best fit all", (s, e) => Grid.BestFitColumns());
            btnSaveLayout = DoButton(oBar, "Save layout", (s, e) => DoSaveLayout());
            btnLoadLayout = DoButton(oBar, "Load layout", (s, e) => DoLoadLayout());
            btnReset = DoButton(oBar, "Reset", (s, e) => DoReset());
            Border pnlTop = new Border { Child = oBar };
            lblStatus = new TextBlock { Margin = new Thickness(8, 3, 8, 3) };
            Border pnlStatus = new Border { Child = lblStatus, BorderThickness = new Thickness(0, 1, 0, 0),
                BorderBrush = SystemColors.ControlDarkBrush };

            TFilterAndFindSales.SetupColumns(Grid.Columns);
            Grid.ShowFilterButtons = true;
            Grid.ShowFilterRow = true;
            Grid.OnFilterChange += GridFilterChange;
            Grid.OnColumnMoved += GridColumnMoved;
            Grid.OnColumnResized += (s, aCol) =>
            {
                if (FTest != null)
                    FTest.Resizes++;
            };

            // the AI query bar: GridAI has no Provider, so the rule based parser
            // answers; assign a TsgcUIAIEventProvider (OnRequest calls the LLM of
            // your choice) to GridAI.Provider to let an LLM answer
            GridAI = new TsgcGridAI { Grid = Grid };
            QueryBar = new TsgcWpfAIQueryBar
            {
                Target = GridAI,
                TextPrompt = "Ask the grid, for example: " + CS_SUGGESTIONS[0],
                Margin = new Thickness(8, 0, 8, 6)
            };
            foreach (string vSuggestion in CS_SUGGESTIONS)
                QueryBar.Suggestions.Add(vSuggestion);
            QueryBar.OnAnswered += (s, e) => FLastAction = "query answered";

            DockPanel oRoot = new DockPanel();
            DockPanel.SetDock(pnlTop, Dock.Top);
            DockPanel.SetDock(QueryBar, Dock.Top);
            DockPanel.SetDock(pnlStatus, Dock.Bottom);
            oRoot.Children.Add(pnlTop);
            oRoot.Children.Add(QueryBar);
            oRoot.Children.Add(pnlStatus);
            oRoot.Children.Add(Grid);
            Content = oRoot;

            Stopwatch vWatch = Stopwatch.StartNew();
            TFilterAndFindSales.Load(Grid.Data);
            FLoadMilliseconds = vWatch.ElapsedMilliseconds;
            // Reset goes back to the layout built above
            FDefaultLayout = Grid.SaveLayoutToString();
            FLayoutFile = Path.Combine(Path.GetTempPath(), "sgcGrid_FilterAndFindWpf_layout.json");
            DoStatus();
            // the check boxes follow the grid: Ctrl+F, the close button of the find
            // panel, the header menu and a layout change the options too
            tmrStatus = new DispatcherTimer { Interval = TimeSpan.FromMilliseconds(250) };
            tmrStatus.Tick += (s, e) => DoStatus();
            tmrStatus.Start();
            Closed += (s, e) =>
            {
                tmrStatus.Stop();
                GridAI.Dispose();
            };

            if (FTestFile != null)
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Left = -32000;
                Top = -32000;
                ShowInTaskbar = false;
                ShowActivated = false;
                ContentRendered += (s, e) => Dispatcher.BeginInvoke(new Action(DoRunTest), DispatcherPriority.Background);
            }
            else
                WindowStartupLocation = WindowStartupLocation.CenterScreen;
        }
```
