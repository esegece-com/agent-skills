# TsgcFMXGantt - Example

Extracted from `uGanttBoard.pas` in the **Planner/FMX/00.QuickStart/04.GanttBoard** demo: the interface `uses` clause, the `TsgcFMXGantt` instance declarations and the routines that use them.

API reference: [TsgcFMXGantt](../reference/api/TsgcFMXGantt.md)
Source demo: `Planner/FMX/00.QuickStart/04.GanttBoard` (file `uGanttBoard.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Dialogs, FMX.Controls.Presentation, FMX.Layouts, System.SysUtils,
  System.DateUtils, System.Classes, FMX.Controls, FMX.Forms, FMX.StdCtrls,
  // sgc
  sgcPlanner_Data, sgcPlanner_FMX, sgcPlanner_Gantt, sgcPlanner_Gantt_FMX,
  sgcPlanner_Kanban, sgcPlanner_Kanban_FMX;

    Gantt: TsgcFMXGantt;

procedure TfrmGanttBoard.FormShow(Sender: TObject);
begin
  { zoom the time axis so the whole project fits in the chart }
  Gantt.ZoomToFit;
end;

```

