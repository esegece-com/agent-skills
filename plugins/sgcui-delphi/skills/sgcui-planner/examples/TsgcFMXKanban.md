# TsgcFMXKanban - Example

Extracted from `uGanttBoard.pas` in the **Planner/FMX/00.QuickStart/04.GanttBoard** demo: the interface `uses` clause, the `TsgcFMXKanban` instance declarations and the routines that use them.

API reference: [TsgcFMXKanban](../reference/api/TsgcFMXKanban.md)
Source demo: `Planner/FMX/00.QuickStart/04.GanttBoard` (file `uGanttBoard.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Dialogs, FMX.Controls.Presentation, FMX.Layouts, System.SysUtils,
  System.DateUtils, System.Classes, FMX.Controls, FMX.Forms, FMX.StdCtrls,
  // sgc
  sgcPlanner_Data, sgcPlanner_FMX, sgcPlanner_Gantt, sgcPlanner_Gantt_FMX,
  sgcPlanner_Kanban, sgcPlanner_Kanban_FMX;

    Board: TsgcFMXKanban;

procedure TfrmGanttBoard.BoardCardMoved(Sender: TObject;
  aItem: TsgcPlannerItem);
begin
  if aItem.Status = 'done' then
    aItem.Progress := 100;
  lblpnlStatus.Text := '  "' + aItem.Title + '" is now ' +
    PlannerData.Statuses.Find(aItem.Status).Caption;
end;

```

