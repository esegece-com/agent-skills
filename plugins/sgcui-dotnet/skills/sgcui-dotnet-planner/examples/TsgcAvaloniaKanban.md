# TsgcAvaloniaKanban - Example

From the shipped demo `Planner\ProjectPlannerAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaKanban`. Open the demo for the whole program.

```csharp
using System;
using System.IO;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Input;
using Avalonia.Interactivity;
using Avalonia.Layout;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcPlanner;
using esegece.sgcUICore;
using PlannerDemo;

        private readonly TsgcAvaloniaKanban FKanban;
        public TFRMProjectPlanner(string aTestFile, string aSnapshotFile)
        {
            FTestFile = aTestFile;
            FSnapshotFile = aSnapshotFile;
            Title = "sgcPlanner ProjectPlanner (Avalonia)";
            Width = 1360;
            Height = 980;
            FPlanner = new TProjectPlanner(this, (aTestFile != null) || (aSnapshotFile != null));

            StackPanel pnlTop = new StackPanel { Margin = new Thickness(8, 8, 8, 4), Spacing = 6 };
            StackPanel pnlRow1 = new StackPanel { Orientation = Orientation.Horizontal, Spacing = 4 };
            Button btnPrior = new Button { Content = "< Week", Width = 80 };
            Button btnToday = new Button { Content = "Today", Width = 80 };
            Button btnNext = new Button { Content = "Week >", Width = 80 };
            chkDark = new CheckBox { Content = "Dark theme", Margin = new Thickness(12, 0, 0, 0) };
            pnlRow1.Children.Add(btnPrior);
            pnlRow1.Children.Add(btnToday);
            pnlRow1.Children.Add(btnNext);
            pnlRow1.Children.Add(chkDark);
            // the second row: the Gantt options and the undo / redo of the data
            StackPanel pnlRow2 = new StackPanel { Orientation = Orientation.Horizontal, Spacing = 4 };
            btnUndo = new Button { Content = "Undo", Width = 70, IsEnabled = false };
            btnRedo = new Button { Content = "Redo", Width = 70, IsEnabled = false };
            // the hints name the step, they show on a disabled button too
            ToolTip.SetShowOnDisabled(btnUndo, true);
            ToolTip.SetShowOnDisabled(btnRedo, true);
            chkTiers = new CheckBox { Content = "3-tier timescale", Margin = new Thickness(12, 0, 0, 0) };
            chkHistogram = new CheckBox { Content = "Resource histogram", Margin = new Thickness(12, 0, 0, 0) };
            cboResource = new ComboBox { Width = 170, IsEnabled = false, VerticalAlignment = VerticalAlignment.Center };
            TextBlock lblHint = new TextBlock { VerticalAlignment = VerticalAlignment.Center,
                Margin = new Thickness(12, 0, 0, 0),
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

            FGantt = new TsgcAvaloniaGantt { Height = 380, Data = FPlanner.Data, InplaceEdit = true };
            FKanban = new TsgcAvaloniaKanban { Data = FPlanner.Data };
            FScheduler = new TsgcAvaloniaScheduler { Data = FPlanner.Data };
            Grid grdBottom = new Grid { ColumnDefinitions = new ColumnDefinitions("790,*") };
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
            chkTiers.IsCheckedChanged += (s, e) => FGantt.TimeScale.TierCount = chkTiers.IsChecked == true ? 3 : 2;
            chkHistogram.IsCheckedChanged += (s, e) => DoHistogramChange();
            cboResource.SelectionChanged += (s, e) => DoResourceChange();
            // the window sees the keys before the controls (tunnel), as KeyPreview in Windows Forms
            AddHandler(KeyDownEvent, DoKeyDown, RoutingStrategies.Tunnel);
            btnPrior.Click += (s, e) => FScheduler.Prior();
            btnToday.Click += (s, e) => FScheduler.GoToday();
            btnNext.Click += (s, e) => FScheduler.Next();
            chkDark.IsCheckedChanged += (s, e) =>
            {
                TsgcUITheme vTheme = chkDark.IsChecked == true ? TsgcUITheme.utDark : TsgcUITheme.utLight;
                FGantt.Theme = vTheme;
                FKanban.Theme = vTheme;
                FScheduler.Theme = vTheme;
            };
            FKanban.OnCardMoved = (s, aItem) => lblStatus.Text = FPlanner.CardMovedText(aItem);
            Opened += (s, e) => Dispatcher.UIThread.Post(DoShown, DispatcherPriority.Background);

            if ((FTestFile != null) || (FSnapshotFile != null))
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Position = new PixelPoint(-32000, -32000);
                ShowInTaskbar = false;
            }
            else
                WindowStartupLocation = WindowStartupLocation.CenterScreen;
        }
```
