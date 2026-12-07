# TsgcVCLKanban - Example

Extracted from `uGanttBoard.pas` in the **Planner/Delphi/00.QuickStart/04.GanttBoard** demo: the interface `uses` clause, the `TsgcVCLKanban` instance declarations and the routines that use them.

API reference: [TsgcVCLKanban](../reference/api/TsgcVCLKanban.md)
Source demo: `Planner/Delphi/00.QuickStart/04.GanttBoard` (file `uGanttBoard.pas`)

```pascal
uses
  SysUtils, DateUtils, Classes, Controls, Forms, ExtCtrls,
  // sgc
  sgcPlanner_Data, sgcPlanner_VCL, sgcPlanner_Gantt, sgcPlanner_Gantt_VCL,
  sgcPlanner_Kanban, sgcPlanner_Kanban_VCL;

    Board: TsgcVCLKanban;

procedure TfrmGanttBoard.BoardCardMoved(Sender: TObject;
  aItem: TsgcPlannerItem);
begin
  if aItem.Status = 'done' then
    aItem.Progress := 100;
  pnlStatus.Caption := '  "' + aItem.Title + '" is now ' +
    PlannerData.Statuses.Find(aItem.Status).Caption;
end;

```

