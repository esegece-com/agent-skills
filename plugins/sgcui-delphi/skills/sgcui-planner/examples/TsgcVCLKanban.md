# TsgcVCLKanban - Example

Extracted from `frmMain.pas` in the **Planner/Delphi/DataSetPlanner** demo: the interface `uses` clause, the `TsgcVCLKanban` instance declarations and the routines that use them.

API reference: [TsgcVCLKanban](../reference/api/TsgcVCLKanban.md)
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

    Kanban: TsgcVCLKanban;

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

procedure TFormMain.DoRunTest;
var
  vItem: TsgcPlannerItem;
  vClone: TClientDataSet;
  vVersion: Int64;
  vLinks: Integer;
  vSnapshot: string;
begin
  FTestLines := TStringList.Create;
  try
    FTestFailed := 0;
    // 1. loading through the field maps
    DoCheck('every task record is an item', PlannerData.Items.Count = CS_TASKS);
    vItem := PlannerData.FindItem('T3');
    DoCheck('ItemFields maps Subject, State, PctDone and Owner',
      (vItem <> nil) and (vItem.Title = 'Wireframes') and
      (vItem.Status = 'doing') and (Round(vItem.Progress) = 60) and
      (vItem.Resources = 'carla'));
    DoCheck('ItemFields maps StartDate and DueDate', (vItem <> nil) and
      (Trunc(vItem.Start) = Trunc(DoBaseDate + 4)) and
      (Trunc(vItem.Finish) = Trunc(DoBaseDate + 8)));
    DoCheck('ParentTask builds the outline', (vItem <> nil) and
      (vItem.ParentId = 'P1') and (PlannerData.FindItem('P1') <> nil) and
      PlannerData.FindItem('P1').IsSummary);
    DoCheck('ResourceFields loads the people',
      (PlannerData.Resources.Count = 3) and
      (PlannerData.Resources.Find('ben') <> nil) and
      (PlannerData.Resources.Find('ben').Name = 'Ben Carter'));
    DoCheck('DependencyFields loads the links',
      PlannerData.Dependencies.Count = CS_LINKS);
    DoCheck('the Gantt and the board share the data',
      (Gantt.Data = PlannerData) and (Kanban.Data = PlannerData));

    // 2. LiveUpdates: a posted record updates its item only
    vVersion := PlannerData.Version;
    cdsTasks.Locate('TaskID', 'T2', []);
    cdsTasks.Edit;
    cdsTasks.FieldByName('Subject').AsString := 'Collect requirements (signed)';
    DoCheck('an unposted edit changes nothing',
      PlannerData.FindItem('T2').Title = 'Collect requirements');
    cdsTasks.Post;
    DoCheck('a posted edit updates the item',
      PlannerData.FindItem('T2').Title = 'Collect requirements (signed)');
    DoCheck('the post raised a data notification',
      PlannerData.Version > vVersion);
    DoAddTask('T20', 'Press release', 18, 2, 'todo', 'ana', 'P1', 0);
    DoCheck('an appended record adds an item',
      (PlannerData.Items.Count = CS_TASKS + 1) and
      (PlannerData.FindItem('T20') <> nil));
    cdsTasks.Locate('TaskID', 'T20', []);
    cdsTasks.Delete;
    DoCheck('a deleted record deletes its item',
      (PlannerData.Items.Count = CS_TASKS) and
      (PlannerData.FindItem('T20') = nil));

    // 3. WriteBack: a change of the data is written to the table
    PlannerData.MoveItem('T4', 'doing', 0);
    DoCheck('a card moved on the board writes State',
      DoTaskText('T4', 'State') = 'doing');
    vItem := PlannerData.FindItem('T6');
    PlannerData.BeginUpdate;
    try
      vItem.Finish := DoBaseDate + 19;
      vItem.Start := DoBaseDate + 14;
    finally
      PlannerData.EndUpdate;
    end;
    DoCheck('a bar moved in the Gantt writes StartDate and DueDate',
      (Trunc(DoTaskDate('T6', 'StartDate')) = Trunc(DoBaseDate + 14)) and
      (Trunc(DoTaskDate('T6', 'DueDate')) = Trunc(DoBaseDate + 19)));
    vItem.Progress := 25;
    DoCheck('a progress change writes PctDone', cdsTasks.Locate('TaskID', 'T6',
      []) and (Round(cdsTasks.FieldByName('PctDone').AsFloat) = 25));
    vItem := PlannerData.AddItem('T21');
    PlannerData.BeginUpdate;
    try
      vItem.Title := 'Launch party';
      vItem.Start := DoBaseDate + 21;
      vItem.Finish := DoBaseDate + 22;
      vItem.Status := 'todo';
    finally
      PlannerData.EndUpdate;
    end;
    DoCheck('a new item appends a record',
      DoTaskText('T21', 'Subject') = 'Launch party');
    vLinks := cdsLinks.RecordCount;
    PlannerData.Dependencies.AddDependency('T8', 'T21');
    DoCheck('a new dependency appends a link record',
      cdsLinks.RecordCount = vLinks + 1);
    PlannerData.DeleteItem('T21');
    DoCheck('a deleted item deletes its record and its links',
      (not cdsTasks.Locate('TaskID', 'T21', [])) and
      (cdsLinks.RecordCount = vLinks));

    // 4. deferred write: nothing is written while the grid edits a record
    vClone := TClientDataSet.Create(nil);
    try
      vClone.CloneCursor(cdsTasks, True);
      cdsTasks.Locate('TaskID', 'T1', []);
      cdsTasks.Edit;
      PlannerData.FindItem('T7').Title := 'QA, fixes and sign-off';
      DoCheck('a change made while the table edits is deferred',
        (cdsTasks.State = dsEdit) and vClone.Locate('TaskID', 'T7', []) and
        (vClone.FieldByName('Subject').AsString = 'QA and fixes'));
      cdsTasks.Post;
      DoCheck('the deferred change is written after the post',
        DoTaskText('T7', 'Subject') = 'QA, fixes and sign-off');
    finally
      vClone.Free;
    end;

    // 5. WriteBack off keeps the table as it is
    chkWriteBack.Checked := False;
    PlannerData.FindItem('T8').Title := 'Go live (moved)';
    DoCheck('with WriteBack off the table is not written',
      DoTaskText('T8', 'Subject') = 'Go live');
    chkWriteBack.Checked := True;
    DoCheck('the check box drives WriteBack', PlannerSource.WriteBack);

    // 6. the window snapshot
    vSnapshot := ChangeFileExt(FTestFile, '.png');
    DoSnapshot(vSnapshot);
{$IF CompilerVersion < 20}
    vSnapshot := ChangeFileExt(vSnapshot, '.bmp');
{$IFEND}
    DoCheck('the window snapshot is written', FileExists(vSnapshot));
    FTestLines.Add(Format('RESULT: %d checks, %d failed', [FTestLines.Count,
      FTestFailed]));
    FTestLines.SaveToFile(FTestFile);
  finally
    FTestLines.Free;
    FTestLines := nil;
  end;
  ExitCode := FTestFailed;
end;

```

