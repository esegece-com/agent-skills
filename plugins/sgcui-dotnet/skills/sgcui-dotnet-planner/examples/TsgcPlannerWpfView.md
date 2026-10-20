# TsgcPlannerWpfView - Example

From the shipped demo `Suite\BindingWpf\TBindingSelfTest.cs`, trimmed to the parts that touch
`TsgcPlannerWpfView`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.Runtime.InteropServices;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Threading;
using esegece.sgcCharts;
using esegece.sgcGrid;
using esegece.sgcPivotGrid;
using esegece.sgcPlanner;
using esegece.sgcUICore;
using sgcUIBinding.ViewModels;
using esegece.sgcDiagram;
using sgcUIBinding.Views;

        private void TestPlanner()
        {
            const string A = "planner";
            Select(FWindow.tabPlanner);
            TPlannerViewModel oVM = FModel.Planner;
            TsgcWpfScheduler oScheduler = FWindow.schedTasks;
            TsgcWpfGantt oGantt = FWindow.ganttTasks;
            // the Scheduler redeclares View as its view kind: the base view model is TsgcPlannerWpfView.View
            TsgcPlannerView oSchedulerView = ((TsgcPlannerWpfView)oScheduler).View;
            TsgcPlannerData oS = oSchedulerView.ActiveData;
            TsgcPlannerData oG = oGantt.View.ActiveData;
            CheckEqual(A, "scheduler items", oVM.Tasks.Count, oS.Items.Count);
            CheckEqual(A, "scheduler resources", oVM.People.Count, oS.Resources.Count);
            CheckEqual(A, "gantt items", oVM.Tasks.Count, oG.Items.Count);
            CheckEqual(A, "gantt dependencies", oVM.Links.Count, oG.Dependencies.Count);
            TsgcPlannerItem oFirst = oG.FindItem("t1");
            Check(A, (oFirst != null) && (oFirst.Title == "Design") && (oFirst.Resources == "ann"),
                "field map: Key, Title and Owner of task t1");
            // add, item change, dependency add and remove
            TPlannerTask oAdded = oVM.AddTask("Review", DateTime.Today.AddDays(3).AddHours(9),
                DateTime.Today.AddDays(3).AddHours(11), "bob", 0);
            CheckEqual(A, "scheduler items after an add", oVM.Tasks.Count, oS.Items.Count);
            CheckEqual(A, "gantt items after an add", oVM.Tasks.Count, oG.Items.Count);
            oAdded.Title = "Code review";
            TsgcPlannerItem oAddedItem = oS.FindItem(oAdded.Key);
            CheckEqual(A, "scheduler title after an item change", "Code review", oAddedItem == null ? null : oAddedItem.Title);
            oVM.Links.Add(new TPlannerLink { From = "t1", To = oAdded.Key });
            CheckEqual(A, "gantt dependencies after an add", oVM.Links.Count, oG.Dependencies.Count);
            oVM.Links.RemoveAt(oVM.Links.Count - 1);
            CheckEqual(A, "gantt dependencies after a remove", oVM.Links.Count, oG.Dependencies.Count);
            // a drag in the Gantt (the bar moved one day in its data): written back to the task
            TPlannerTask oBuild = oVM.Tasks[1];
            DateTime vBegin = oBuild.Begin.AddDays(1);
            DateTime vEnd = oBuild.End.AddDays(1);
            TsgcPlannerItem oBar = oG.FindItem(oBuild.Key);
            oG.Items.BeginUpdate();
            try
            {
                oBar.StartTime = sgcPlanner_DateUtils.sgcPlannerTimeOf(vBegin);
                oBar.FinishTime = sgcPlanner_DateUtils.sgcPlannerTimeOf(vEnd);
            }
            finally
            {
                oG.Items.EndUpdate();
            }
            Pump(30);
            CheckEqual(A, "task Begin written back by the Gantt", vBegin, oBuild.Begin);
            CheckEqual(A, "task End written back by the Gantt", vEnd, oBuild.End);
            TsgcPlannerItem oSchedulerBuild = oS.FindItem(oBuild.Key);
            CheckEqual(A, "the scheduler follows the written back task", sgcPlanner_DateUtils.sgcPlannerTimeOf(vBegin),
                oSchedulerBuild == null ? 0L : oSchedulerBuild.StartTime);
            // selection: view model -> both views, view -> view model -> other view and the list
            oVM.SelectedTask = oVM.Tasks[2];
            PumpUntil(() => (oGantt.View.SelectedId == "t3") && (oSchedulerView.SelectedId == "t3"), CS_WAIT);
            CheckEqual(A, "gantt SelectedId from SelectedTask", "t3", oGantt.View.SelectedId);
            CheckEqual(A, "scheduler SelectedId from SelectedTask", "t3", oSchedulerView.SelectedId);
            oGantt.View.SelectedId = "t1";
            PumpUntil(() => ReferenceEquals(oVM.SelectedTask, oVM.Tasks[0]), CS_WAIT);
            Check(A, ReferenceEquals(oVM.SelectedTask, oVM.Tasks[0]), "a Gantt selection reaches SelectedTask");
            Check(A, ReferenceEquals(FWindow.lstTasks.SelectedItem, oVM.Tasks[0]), "and the list");
            PumpUntil(() => oSchedulerView.SelectedId == "t1", CS_WAIT);
            CheckEqual(A, "and the scheduler", "t1", oSchedulerView.SelectedId);
            // remove
            oVM.SelectedTask = oAdded;
            oVM.RemoveSelected();
            CheckEqual(A, "scheduler items after a remove", oVM.Tasks.Count, oS.Items.Count);
            CheckEqual(A, "gantt items after a remove", oVM.Tasks.Count, oG.Items.Count);
        }
```
