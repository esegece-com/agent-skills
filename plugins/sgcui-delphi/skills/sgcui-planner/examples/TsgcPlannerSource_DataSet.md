# TsgcPlannerSource_DataSet - Example

Extracted from `frmMain.pas` in the **Planner/Delphi/DataSetPlanner** demo: the interface `uses` clause, the `TsgcPlannerSource_DataSet` instance declarations and the routines that use them.

API reference: [TsgcPlannerSource_DataSet](../reference/api/TsgcPlannerSource_DataSet.md)
Source demo: `Planner/Delphi/DataSetPlanner` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Grids, DBGrids, DBCtrls, DB, DBClient, MidasLib,
  Variants,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcPlanner_Data, sgcPlanner_View, sgcPlanner_Gantt,
  sgcPlanner_Kanban, sgcPlanner_Gantt_VCL, sgcPlanner_Kanban_VCL,
  sgcPlanner_Source_DataSet;

    PlannerSource: TsgcPlannerSource_DataSet;

procedure TFormMain.FormCreate(Sender: TObject);
var
  vArg: string;
begin
  FNextId := 10;
  // the Kanban columns are the statuses of the data
  PlannerData.Statuses.AddStatus('todo', 'To do', $FF94A3B8);
  PlannerData.Statuses.AddStatus('doing', 'In progress', $FF2A78D6);
  PlannerData.Statuses.AddStatus('review', 'Review', $FFD97706);
  PlannerData.Statuses.AddStatus('done', 'Done', $FF16A34A);
  DoCreateDataSets;
  DoMapFields;
  PlannerData.OnChange := DoDataChange;
  // two way editing
  PlannerSource.OnBeforeWriteBack := DoBeforeWriteBack;
  PlannerSource.OnWriteBack := DoWriteBack;
  PlannerSource.OnWriteBackError := DoWriteBackError;
  // the grid row selects its card and its bar
  PlannerSource.FollowCursor := True;
  // Active loads the three tables in one update
  PlannerSource.Active := True;
  Gantt.TreeWidth := 330;
  Gantt.ExpandAll;
  Gantt.ScrollToTime(DoBaseDate - 1);
  Kanban.SwimlaneBy := pslResource;
  DoShowInfo;
  // hidden switches used by the build verification:
  // /snapshot <file.png> saves the window to a PNG file (a BMP on Delphi 7)
  // and exits; /test [file.txt] (also -test and --test) edits the tables
  // and the planner, writes one PASS / FAIL line per check to the file and
  // exits with the failure count
  if DoFindSwitch('snapshot', vArg) and (vArg <> '') then
  begin
    FSnapshotFile := vArg;
    tmrSnapshot.Enabled := True;
  end
  else if DoFindSwitch('test', vArg) then
  begin
    if vArg <> '' then
      FTestFile := vArg
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'datasetplanner_test.txt';
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.DoMapFields;
begin
  // the task table has its own field names: map them
  PlannerSource.ItemFields.IdField := 'TaskID';
  PlannerSource.ItemFields.TitleField := 'Subject';
  PlannerSource.ItemFields.StartField := 'StartDate';
  PlannerSource.ItemFields.FinishField := 'DueDate';
  PlannerSource.ItemFields.StatusField := 'State';
  PlannerSource.ItemFields.ProgressField := 'PctDone';
  PlannerSource.ItemFields.ResourcesField := 'Owner';
  PlannerSource.ItemFields.ParentField := 'ParentTask';
  // the people and the links
  PlannerSource.ResourceFields.IdField := 'PersonID';
  PlannerSource.ResourceFields.NameField := 'FullName';
  PlannerSource.ResourceFields.ColorField := 'Tint';
  PlannerSource.ResourceFields.CapacityField := 'Load';
  PlannerSource.DependencyFields.FromField := 'FromTask';
  PlannerSource.DependencyFields.ToField := 'ToTask';
  PlannerSource.DependencyFields.KindField := 'LinkType';
  PlannerSource.DataSet := cdsTasks;
  PlannerSource.ResourceDataSet := cdsPeople;
  PlannerSource.DependencyDataSet := cdsLinks;
end;

procedure TFormMain.chkLiveClick(Sender: TObject);
begin
  PlannerSource.LiveUpdates := chkLive.Checked;
end;

procedure TFormMain.chkWriteBackClick(Sender: TObject);
begin
  PlannerSource.WriteBack := chkWriteBack.Checked;
end;

{ ... truncated, see the full demo at Planner/Delphi/DataSetPlanner/frmMain.pas }
```

