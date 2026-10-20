# TsgcPlannerMSProject - Example

Extracted from `frmMain.pas` in the **Planner/Delphi/ProjectGantt** demo: the interface `uses` clause, the `TsgcPlannerMSProject` instance declarations and the routines that use them.

API reference: [TsgcPlannerMSProject](../reference/api/TsgcPlannerMSProject.md)
Source demo: `Planner/Delphi/ProjectGantt` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgc
  sgcUICore_Theme, sgcPlanner_Data, sgcPlanner_View, sgcPlanner_VCL,
  sgcPlanner_Gantt, sgcPlanner_Gantt_VCL, sgcPlanner_MSProject,
  sgcPlanner_Renderer;

    MSProject1: TsgcPlannerMSProject;

procedure TFormMain.btnOpenClick(Sender: TObject);
begin
  if not dlgOpen.Execute then
    Exit;
  // Replace: the tasks, links, calendar and project start come from the file
  MSProject1.ImportFromFile(dlgOpen.FileName);
  VCLGantt1.Schedule;
  VCLGantt1.ZoomToFit;
  DoFillResources;
  PlannerData1.Undo.Clear;
  DoStatus(Format('%s: %d tasks, %d links, %d warnings. Critical path: %s',
    [ExtractFileName(dlgOpen.FileName), PlannerData1.Items.Count,
    PlannerData1.Dependencies.Count, MSProject1.WarningCount, DoCriticalText]));
end;

procedure TFormMain.btnSaveClick(Sender: TObject);
begin
  if not dlgSave.Execute then
    Exit;
  MSProject1.ExportToFile(dlgSave.FileName);
  DoStatus('Saved ' + dlgSave.FileName);
end;

{ ... truncated, see the full demo at Planner/Delphi/ProjectGantt/frmMain.pas }
```

