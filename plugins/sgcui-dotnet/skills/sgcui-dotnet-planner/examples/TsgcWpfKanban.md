# TsgcWpfKanban - Example

From the shipped demo `Planner\ProjectPlannerWpf\Program.cs`, trimmed to the parts that touch
`TsgcWpfKanban`. Open the demo for the whole program.

```csharp
using System;
using System.IO;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Input;
using System.Windows.Threading;
using esegece.sgcPlanner;
using esegece.sgcUICore;
using PlannerDemo;

        private readonly TsgcWpfKanban FKanban;
        public TFRMProjectPlanner(string aTestFile, string aSnapshotFile)
        {
            FTestFile = aTestFile;
            FSnapshotFile = aSnapshotFile;
            Title = "sgcPlanner ProjectPlanner (WPF)";
            Width = 1360;
            Height = 980;
            FPlanner = new TProjectPlanner(this, (aTestFile != null) || (aSnapshotFile != null));

            StackPanel pnlTop = new StackPanel { Margin = new Thickness(8, 8, 8, 4) };
            StackPanel pnlRow1 = new StackPanel { Orientation = Orientation.Horizontal };
            Button btnPrior = new Button { Content = "< Week", Width = 80, Margin = new Thickness(0, 0, 4, 0) };
            Button btnToday = new Button { Content = "Today", Width = 80, Margin = new Thickness(0, 0, 4, 0) };
            Button btnNext = new Button { Content = "Week >", Width = 80, Margin = new Thickness(0, 0, 16, 0) };
            chkDark = new CheckBox { Content = "Dark theme", VerticalAlignment = VerticalAlignment.Center };
            pnlRow1.Children.Add(btnPrior);
            pnlRow1.Children.Add(btnToday);
            pnlRow1.Children.Add(btnNext);
            pnlRow1.Children.Add(chkDark);
            // the second row: the Gantt options and the undo / redo of the data
            StackPanel pnlRow2 = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(0, 6, 0, 0) };
            btnUndo = new Button { Content = "Undo", Width = 70, Margin = new Thickness(0, 0, 4, 0), IsEnabled = false };
            btnRedo = new Button { Content = "Redo", Width = 70, Margin = new Thickness(0, 0, 16, 0), IsEnabled = false };
            // the hints name the step, they show on a disabled button too
            ToolTipService.SetShowOnDisabled(btnUndo, true);
            ToolTipService.SetShowOnDisabled(btnRedo, true);
            chkTiers = new CheckBox { Content = "3-tier timescale", VerticalAlignment = VerticalAlignment.Center,
                Margin = new Thickness(0, 0, 16, 0) };
            chkHistogram = new CheckBox { Content = "Resource histogram", VerticalAlignment = VerticalAlignment.Center,
                Margin = new Thickness(0, 0, 8, 0) };
            cboResource = new ComboBox { Width = 150, IsEnabled = false, Margin = new Thickness(0, 0, 16, 0) };
            TextBlock lblHint = new TextBlock { VerticalAlignment = VerticalAlignment.Center,
                Text = "F2 renames the selected task in the Gantt grid. Ctrl+Z / Ctrl+Y undo and redo a drag or an edit." };
            pnlRow2.Children.Add(btnUndo);
            pnlRow2.Children.Add(btnRedo);
            pnlRow2.Children.Add(chkTiers);
            pnlRow2.Children.Add(chkHistogram);
            pnlRow2.Children.Add(cboResource);
            pnlRow2.Children.Add(lblHint);
            pnlTop.Children.Add(pnlRow1);
            pnlTop.Children.Add(pnlRow2);
            lblStatus = new TextBlock { Margin = new Thickness(8, 4, 8, 4),
                Text = "Drag a card on the board and watch the Gantt and the Scheduler follow." };

            FGantt = new TsgcWpfGantt { Height = 380, Data = FPlanner.Data, InplaceEdit = true };
            FKanban = new TsgcWpfKanban { Data = FPlanner.Data };
            FScheduler = new TsgcWpfScheduler { Data = FPlanner.Data };
            Grid grdBottom = new Grid();
            grdBottom.ColumnDefinitions.Add(new ColumnDefinition { Width = new GridLength(790) });
            grdBottom.ColumnDefinitions.Add(new ColumnDefinition());
            Grid.SetColumn(FScheduler, 1);
            grdBottom.Children.Add(FKanban);
            grdBottom.Children.Add(FScheduler);
            DockPanel pnlMain = new DockPanel();
            DockPanel.SetDock(pnlTop, Dock.Top);
            DockPanel.SetDock(lblStatus, Dock.Bottom);
            DockPanel.SetDock(FGantt, Dock.Top);
            pnlMain.Children.Add(pnlTop);
            pnlMain.Children.Add(lblStatus);
            pnlMain.Children.Add(FGantt);
            pnlMain.Children.Add(grdBottom);
            Content = pnlMain;
            FPlanner.SetupViews();
            DoFillResources();
            // the undo history starts with the generated project
            FPlanner.Data.Undo.Clear();
            FPlanner.Data.Undo.OnChange = (s) => DoUndoChange();
            DoUndoChange();
            FPlanner.ExtraChecks = DoExtraChecks;

            btnUndo.Click += (s, e) => DoUndo();
            btnRedo.Click += (s, e) => DoRedo();
            // the top tier shows the unit above the major tier (TimeScale.TopFormat)
            chkTiers.Checked += (s, e) => FGantt.TimeScale.TierCount = 3;
            chkTiers.Unchecked += (s, e) => FGantt.TimeScale.TierCount = 2;
            chkHistogram.Checked += (s, e) => DoHistogramChange();
            chkHistogram.Unchecked += (s, e) => DoHistogramChange();
            cboResource.SelectionChanged += (s, e) => DoResourceChange();
            // the window sees the keys before the controls, as KeyPreview in Windows Forms
            PreviewKeyDown += DoKeyDown;
            btnPrior.Click += (s, e) => FScheduler.Prior();
            btnToday.Click += (s, e) => FScheduler.GoToday();
            btnNext.Click += (s, e) => FScheduler.Next();
            chkDark.Click += (s, e) =>
            {
                TsgcUITheme vTheme = chkDark.IsChecked == true ? TsgcUITheme.utDark : TsgcUITheme.utLight;
                FGantt.Theme = vTheme;
                FKanban.Theme = vTheme;
                FScheduler.Theme = vTheme;
            };
            FKanban.OnCardMoved = (s, aItem) => lblStatus.Text = FPlanner.CardMovedText(aItem);
            ContentRendered += (s, e) => Dispatcher.BeginInvoke(DispatcherPriority.ApplicationIdle,
                new Action(DoShown));

            if ((FTestFile != null) || (FSnapshotFile != null))
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Left = -32000;
                Top = -32000;
                ShowInTaskbar = false;
            }
            else
                WindowStartupLocation = WindowStartupLocation.CenterScreen;
        }
```
