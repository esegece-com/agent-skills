# TsgcPlannerAvaloniaView - Example

From the shipped demo `Suite\BindingAvalonia\TBindingSelfTest.cs`, trimmed to the parts that touch
`TsgcPlannerAvaloniaView`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Styling;
using esegece.sgcCharts;
using esegece.sgcGrid;
using esegece.sgcPivotGrid;
using esegece.sgcPlanner;
using esegece.sgcUICore;
using esegece.sgcDiagram;

        private static TsgcPlannerData DataOf(TsgcPlannerAvaloniaView aView)
        {
            return aView.View.ActiveData;
        }

        private async Task DoPlanner()
        {
            TPlannerViewModel oVm = FModel.Planner;
            TsgcAvaloniaScheduler oScheduler = FWindow.scheduler;
            TsgcAvaloniaGantt oGantt = FWindow.gantt;
            await DoShow(FWindow.tabPlanner);
            Check(await WaitFor(() => DataOf(oScheduler).Items.Count == 4), "Scheduler: 4 items");
            Check(DataOf(oScheduler).Resources.Count == 3, "Scheduler: 3 resources");
            Check(await WaitFor(() => DataOf(oGantt).Items.Count == 4), "Gantt: 4 items");
            Check(await WaitFor(() => DataOf(oGantt).Dependencies.Count == 3), "Gantt: 3 dependencies");
            TsgcPlannerItem oDesign = DataOf(oGantt).FindItem("t1");
            Check(oDesign != null && oDesign.Title == "Design" && oDesign.Start == oVm.Tasks[0].Begin,
                "field map: Key, Name and Begin read from the task");

            TPlannerTask oNew = oVm.AddTask();
            Check(await WaitFor(() => DataOf(oScheduler).Items.Count == 5 && DataOf(oGantt).Items.Count == 5),
                "task added to both views");
            Check(await WaitFor(() => DataOf(oGantt).Dependencies.Count == 4), "link added: 4 dependencies");
            Check(await WaitFor(() => oScheduler.SelectedItem == oNew && oGantt.SelectedItem == oNew),
                "view model Selected selects the task in both views");
            Check(((TsgcPlannerAvaloniaView)oGantt).View.SelectedId == oNew.Key, "Gantt selection id = task key");

            // a drag ends as a start and finish change of the planner item: write it back
            TPlannerTask oBuild = oVm.Tasks[1];
            DateTime vBegin = oBuild.Begin.AddDays(1);
            DateTime vEnd = oBuild.End.AddDays(1);
            TsgcPlannerItem oItem = DataOf(oGantt).FindItem(oBuild.Key);
            Check(oItem != null, "Gantt item of the task");
            if (oItem != null)
            {
                oItem.Finish = vEnd;
                oItem.Start = vBegin;
            }
            Check(await WaitFor(() => oBuild.Begin == vBegin && oBuild.End == vEnd), "item moved in the Gantt data (what a drag does) written back to Begin and End");
            Check(await WaitFor(() => DataOf(oScheduler).FindItem(oBuild.Key).Start == vBegin),
                "the Scheduler follows the written back task");

            oVm.Selected = oVm.Tasks[2];
            oVm.ShiftSelected();
            TPlannerTask oTest = oVm.Tasks[2];
            Check(await WaitFor(() => DataOf(oGantt).FindItem(oTest.Key).Start == oTest.Begin &&
                DataOf(oScheduler).FindItem(oTest.Key).Finish == oTest.End), "view model shift moves the item in both views");
            Check(await WaitFor(() => FWindow.lstTasks.SelectedItem == oTest), "list shares the selection");
        }
```
