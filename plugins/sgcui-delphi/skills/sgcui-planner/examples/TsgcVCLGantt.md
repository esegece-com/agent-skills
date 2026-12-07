# TsgcVCLGantt - Example

Extracted from `uGanttBoard.pas` in the **Planner/Delphi/00.QuickStart/04.GanttBoard** demo: the interface `uses` clause, the `TsgcVCLGantt` instance declarations and the routines that use them.

API reference: [TsgcVCLGantt](../reference/api/TsgcVCLGantt.md)
Source demo: `Planner/Delphi/00.QuickStart/04.GanttBoard` (file `uGanttBoard.pas`)

```pascal
uses
  SysUtils, DateUtils, Classes, Controls, Forms, ExtCtrls,
  // sgc
  sgcPlanner_Data, sgcPlanner_VCL, sgcPlanner_Gantt, sgcPlanner_Gantt_VCL,
  sgcPlanner_Kanban, sgcPlanner_Kanban_VCL;

    Gantt: TsgcVCLGantt;

procedure TfrmGanttBoard.FormShow(Sender: TObject);
begin
  { zoom the time axis so the whole project fits in the chart }
  Gantt.ZoomToFit;
end;

```

