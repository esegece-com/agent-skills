# TsgcAvaloniaRadialGauge - Example

From the shipped demo `Suite\Accessibility\Avalonia\AccWindow.cs`, trimmed to the parts that touch
`TsgcAvaloniaRadialGauge`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Globalization;
using Avalonia;
using Avalonia.Automation;
using Avalonia.Automation.Peers;
using Avalonia.Controls;
using Avalonia.Headless;
using Avalonia.Input;
using Avalonia.Layout;
using Avalonia.LogicalTree;
using Avalonia.Media;
using Avalonia.Threading;
using Avalonia.VisualTree;
using esegece.sgcCharts;
using esegece.sgcDashboard;
using esegece.sgcDiagram;
using esegece.sgcEditors;
using esegece.sgcGauges;
using esegece.sgcGrid;
using esegece.sgcNavigation;
using esegece.sgcPivotGrid;
using esegece.sgcPlanner;
using esegece.sgcToolbar;
using esegece.sgcUICore;
using esegece.sgcWizard;

        private void DoBuildTabs()
        {
            // grid
            TsgcAvaloniaGrid oGrid = DoNamed(new TsgcAvaloniaGrid(), "Orders");
            FPages[0].Content = oGrid;
            oGrid.Columns.Add("order", "Order").Width = 90;
            oGrid.Columns.Add("customer", "Customer").Width = 220;
            oGrid.Columns.Add("city", "City").Width = 140;
            oGrid.Columns.Add("amount", "Amount", TsgcGridDataType.gdtFloat).Width = 120;
            oGrid.Data.BeginUpdate();
            try
            {
                for (int i = 0; i < 10; i++)
                    oGrid.Data.AppendRow((1001 + i).ToString(CultureInfo.InvariantCulture),
                        "SO-" + (1001 + i).ToString(CultureInfo.InvariantCulture), AccTexts.Customers[i],
                        AccTexts.Cities[i], 1200.0 + i * 315.5);
            }
            finally
            {
                oGrid.Data.EndUpdate();
            }

            // pivot grid and its field list
            DockPanel oPivotPage = new DockPanel();
            FPages[1].Content = oPivotPage;
            TsgcAvaloniaPivotGrid oPivot = DoNamed(new TsgcAvaloniaPivotGrid(), "Sales by region");
            AccSamples.FillPivot(oPivot.Pivot);
            TsgcAvaloniaPivotFieldList oFields = DoNamed(new TsgcAvaloniaPivotFieldList { Width = 260 }, "Pivot fields");
            oFields.PivotGrid = oPivot;
            DockPanel.SetDock(oFields, Dock.Right);
            oPivotPage.Children.Add(oFields);
            oPivotPage.Children.Add(oPivot);

            // charts
            TsgcAvaloniaChart oChart = DoNamed(new TsgcAvaloniaChart(), "Sales and costs chart");
            oChart.Chart = AccSamples.Chart();
            FPages[2].Content = oChart;

            // gauges
            Canvas oGauges = new Canvas();
            FPages[3].Content = oGauges;
            TsgcAvaloniaRadialGauge oRadial = DoPlace(oGauges, DoTabStop(new TsgcAvaloniaRadialGauge()), "", 20, 20, 300, 300);
            AutomationProperties.SetName(oRadial, "Temperature");
            oRadial.Animation.Enabled = false;
            oRadial.Units = "°C";
            oRadial.Scales[0].Minimum = 0;
            oRadial.Scales[0].Maximum = 40;
            oRadial.Value = 21.5;
            TsgcAvaloniaLinearGauge oLinear = DoPlace(oGauges, DoTabStop(new TsgcAvaloniaLinearGauge()), "", 360, 20, 160, 300);
            AutomationProperties.SetName(oLinear, "Stock level");
            oLinear.Animation.Enabled = false;
            oLinear.Units = "%";
            oLinear.Scales[0].Minimum = 0;
            oLinear.Scales[0].Maximum = 100;
            oLinear.Value = 68;

            // dashboard
            TsgcAvaloniaDashboard oBoard = DoNamed(new TsgcAvaloniaDashboard(), "Sales");
            FPages[4].Content = oBoard;
            oBoard.Columns = 12;
            oBoard.RowHeight = 60;
            oBoard.AutoFlow = false;
            string[] vKpi = { "Revenue", "New customers" };
            string[] vValues = { "64.2k", "128" };
            for (int i = 0; i < 2; i++)
            {
                TsgcAvaloniaDashboardTile oTile = new TsgcAvaloniaDashboardTile { Title = vKpi[i], ShowHeader = false, Col = i * 4, Row = 0, ColSpan = 4, RowSpan = 2 };
                oBoard.Tiles.Add(oTile);
                oTile.Content = DoNamed(new TsgcAvaloniaKPICard { Title = vKpi[i], Value = vValues[i] }, vKpi[i]);
            }
            TsgcAvaloniaDashboardTile oGaugeTile = new TsgcAvaloniaDashboardTile { Title = "Monthly target", ShowHeader = true, Col = 8, Row = 0, ColSpan = 4, RowSpan = 5 };
            oBoard.Tiles.Add(oGaugeTile);
            TsgcAvaloniaRadialGauge oTarget = DoNamed(new TsgcAvaloniaRadialGauge(), "Monthly target");
            oTarget.Animation.Enabled = false;
            oTarget.Units = "%";
            oTarget.Value = 87;
            oGaugeTile.Content = oTarget;

            // planner: scheduler, Gantt and Kanban as sub tabs
            TabControl oPlanner = new TabControl();
            AutomationProperties.SetName(oPlanner, "Planner views");
            FPages[5].Content = oPlanner;
            TsgcAvaloniaScheduler oScheduler = DoNamed(new TsgcAvaloniaScheduler(), "Appointments");
            oScheduler.Options.DayStartHour = 8;
            oScheduler.Options.DayEndHour = 18;
            oScheduler.Data = AccSamples.SchedulerData();
            oScheduler.View = TsgcPlannerSchedulerViewKind.psvWorkWeek;
            oScheduler.Date = new DateTime(2026, 10, 7);
            oPlanner.Items.Add(new TabItem { Header = "Scheduler", Content = oScheduler });
            TsgcAvaloniaGantt oGantt = DoNamed(new TsgcAvaloniaGantt(), "Project plan");
            oGantt.Data = AccSamples.GanttData();
            oGantt.TimeScale.Zoom = TsgcPlannerZoom.pzWeeks;
            oGantt.ScrollToTime(new DateTime(2026, 9, 18));
            oPlanner.Items.Add(new TabItem { Header = "Gantt", Content = oGantt });
            TsgcAvaloniaKanban oKanban = DoNamed(new TsgcAvaloniaKanban(), "Order board");
            oKanban.ShowUnknownColumn = false;
            oKanban.Columns.Clear();
            oKanban.Columns.AddColumn("k0", "To do").Width = 240;
            oKanban.Columns.AddColumn("k1", "Doing").Width = 240;
            oKanban.Columns.AddColumn("k2", "Done").Width = 240;
            oKanban.Data = AccSamples.KanbanData();
            oPlanner.Items.Add(new TabItem { Header = "Kanban", Content = oKanban });
            oPlanner.SelectedIndex = 0;

            // diagram with its palette
            DockPanel oDiagramPage = new DockPanel();
            FPages[6].Content = oDiagramPage;
            TsgcAvaloniaDiagramView oDiagram = DoNamed(new TsgcAvaloniaDiagramView { ShowGrid = false }, "Order workflow");
            AccSamples.FillDiagram(oDiagram.Diagram);
            TsgcAvaloniaDiagramPalette oPalette = DoNamed(new TsgcAvaloniaDiagramPalette { Width = 180 }, "Shapes");
            oPalette.View = oDiagram;
            DockPanel.SetDock(oPalette, Dock.Left);
            oDiagramPage.Children.Add(oPalette);
            oDiagramPage.Children.Add(oDiagram);

            // wizard (embedded)
            TsgcAvaloniaWizard oWizard = DoNamed(new TsgcAvaloniaWizard(), "New customer");
            FPages[7].Content = oWizard;
            oWizard.StepperPosition = TsgcWizardStepperPosition.wspLeft;
            oWizard.ShowCancel = true;
            string[] vSteps = { "Customer", "Address", "Confirm" };
            foreach (string vStep in vSteps)
                oWizard.AddPage(vStep);
            oWizard.GoToPage(0);

            // navigation
            DockPanel oNavPage = new DockPanel { LastChildFill = false };
            FPages[8].Content = oNavPage;
            TsgcAvaloniaNavigationBar oNav = DoNamed(new TsgcAvaloniaNavigationBar { Width = 220 }, "Main menu");
            string[] vNav = { "Home", "Customers", "Orders", "Invoices", "Reports", "Settings" };
            foreach (string vItem in vNav)
                oNav.Items.AddItem(vItem);
            oNav.Items[2].Badge = "4";
            DockPanel.SetDock(oNav, Dock.Left);
            oNavPage.Children.Add(oNav);

            // toolbar and status bar
            DockPanel oToolPage = new DockPanel { LastChildFill = false };
            FPages[9].Content = oToolPage;
            TsgcAvaloniaToolbar oToolbar = D
// ... trimmed
```
