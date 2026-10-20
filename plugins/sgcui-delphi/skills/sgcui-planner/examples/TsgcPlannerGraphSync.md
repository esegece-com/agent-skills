# TsgcPlannerGraphSync - Example

Extracted from `frmMain.pas` in the **Planner/Delphi/OutlookCalendarSync** demo: the interface `uses` clause, the `TsgcPlannerGraphSync` instance declarations and the routines that use them.

API reference: [TsgcPlannerGraphSync](../reference/api/TsgcPlannerGraphSync.md)
Source demo: `Planner/Delphi/OutlookCalendarSync` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcWebSocket_Types, sgcHTTP_OAuth2_Client_Microsoft, sgcUICore_JSON,
  sgcPlanner_DateUtils, sgcPlanner_Data, sgcPlanner_View, sgcPlanner_Scheduler,
  sgcPlanner_Scheduler_VCL, sgcPlannerWS_Classes, sgcPlannerWS_Google,
  sgcPlannerWS_Graph;

    GraphSync: TsgcPlannerGraphSync;
    FSync: TsgcPlannerGraphSync;

procedure TFormMain.FormCreate(Sender: TObject);
var
  vArg: string;
begin
  // TsgcPlannerGraphSync is not registered in the IDE yet, so it is created
  // here instead of being dropped on the form
  GraphSync := TsgcPlannerGraphSync.Create(Self);
  GraphSync.Data := PlannerData;
  DoAssignEvents(GraphSync);
  FSync := GraphSync;
  cbDirection.ItemIndex := 0;
  cbConflict.ItemIndex := 0;
  cbView.ItemIndex := 0;
  Scheduler.Date := Date;
  Scheduler.ScrollToTime(Date + EncodeTime(8, 0, 0, 0));
  DoShowInfo;
  DoShowDetails;
  // hidden switches used by the build verification, both with the fixture
  // sync:
  // /snapshot <file.png> runs a first sync, saves the window to a PNG file
  // (a BMP on Delphi 7) and exits;
  // /test [file.txt] (also -test and --test) syncs, edits, resolves
  // conflicts and fails on purpose, writes one PASS / FAIL line per check to
  // the file and exits with the failure count
  if DoFindSwitch('snapshot', vArg) and (vArg <> '') then
  begin
    FSnapshotFile := vArg;
    DoUseFixture;
    tmrSnapshot.Enabled := True;
  end
  else if DoFindSwitch('test', vArg) then
  begin
    if vArg <> '' then
      FTestFile := vArg
    else
      FTestFile := ExtractFilePath(ParamStr(0)) +
        'outlookcalendarsync_test.txt';
    DoUseFixture;
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.DoAssignEvents(aSync: TsgcPlannerGraphSync);
begin
  aSync.OnConflict := GraphSyncConflict;
  aSync.OnError := GraphSyncError;
  aSync.OnGetToken := GraphSyncGetToken;
  aSync.OnSyncDone := GraphSyncSyncDone;
end;

procedure TFormMain.DoUseFixture;
begin
  GraphSync.Active := False;
  GraphSync.Data := nil;
  FFixture := TFixtureGraphSync.Create(Self);
  FFixture.Data := PlannerData;
  DoAssignEvents(FFixture);
  FSync := FFixture;
  Scheduler.Date := DoBaseDate;
  Scheduler.ScrollToTime(DoBaseDate + EncodeTime(8, 0, 0, 0));
end;

function TFormMain.DoApplySettings: Boolean;
begin
  Result := Trim(txtToken.Text) <> '';
  if not Result then
  begin
    DoLog('Press Sign in, or paste a Microsoft Graph access token in the ' +
      'Access token box first');
    Exit;
  end;
  // an empty calendar id syncs the default calendar (/me/calendar)
  FSync.CalendarId := Trim(txtCalendar.Text);
  if cbDirection.ItemIndex >= 0 then
    FSync.Direction := TsgcPlannerGraphDirection(cbDirection.ItemIndex);
end;

procedure TFormMain.DoShowInfo;
begin
  if FSync.LastSyncTime > 0 then
    lblInfo.Caption := Format('%d items, last sync %s',
      [PlannerData.Items.Count, FormatDateTime('hh:nn:ss', FSync.LastSyncTime)])
  else
    lblInfo.Caption := Format('%d items, not synced yet',
      [PlannerData.Items.Count]);
end;

procedure TFormMain.btnSyncClick(Sender: TObject);
begin
  if not DoApplySettings then
    Exit;
  if FSync.Busy then
  begin
    DoLog('A sync is running');
    Exit;
  end;
  // the sync runs in a worker thread and changes the items in the main
  // thread
  DoLog('Sync started');
  if not FSync.SyncAsync then
    DoLog('The sync did not start');
end;

procedure TFormMain.chkAutoSyncClick(Sender: TObject);
var
  vSeconds: Integer;
begin
  if chkAutoSync.Checked then
  begin
    if not DoApplySettings then
    begin
      chkAutoSync.Checked := False;
      Exit;
    end;
    vSeconds := StrToIntDef(Trim(txtInterval.Text), 300);
    if vSeconds < 30 then
      vSeconds := 30;
    txtInterval.Text := IntToStr(vSeconds);
    // syncs at once, then every vSeconds seconds while Active
    FSync.AutoSyncInterval := vSeconds;
    DoLog(Format('Auto sync every %d seconds', [vSeconds]));
  end
  else if FSync.AutoSyncInterval <> 0 then
  begin
    FSync.AutoSyncInterval := 0;
    DoLog('Auto sync off');
  end;
end;

procedure TFormMain.GraphSyncGetToken(Sender: TObject; var aToken: string);
begin
  // called in the main thread before each sync: the token of the edit,
  // pasted or set by Sign in
  aToken := Trim(txtToken.Text);
end;

procedure TFormMain.GraphSyncConflict(Sender: TObject; aItem: TsgcPlannerItem;
  const aEventJSON: string; var aResolution: TsgcPlannerGraphResolution);
begin
  // the item changed here and in Outlook since the last sync: the Conflicts
  // list picks the outcome (the default, mgrLastModified, compares the times)
  if cbConflict.ItemIndex >= 0 then
    aResolution := TsgcPlannerGraphResolution(cbConflict.ItemIndex);
  Inc(FConflictCount);
  DoLog(Format('Conflict: "%s" here, "%s" in Outlook: %s',
    [aItem.Title, DoJSONValue(aEventJSON, 'subject'),
    CS_RESOLUTIONS[aResolution]]));
end;

procedure TFormMain.GraphSyncError(Sender: TObject; const aError: string);
begin
  Inc(FErrorCount);
  Inc(FEndCount);
  DoLog('Error: ' + aError);
  DoShowInfo;
end;

procedure TFormMain.GraphSyncSyncDone(Sender: TObject;
  aPulled, aPushed, aDeleted, aConflicts: Integer);
begin
  FDonePulled := aPulled;
  FDonePushed := aPushed;
  FDoneConflicts := aConflicts;
  Inc(FEndCount);
  DoLog(Format('Sync done: %d pulled, %d pushed, %d deleted, %d conflicts',
    [aPulled, aPushed, aDeleted, aConflicts]));
  DoShowInfo;
  DoShowDetails;
end;

function TFormMain.DoWaitEnd(aEndCount: Integer): Boolean;
var
  vStart: Cardinal;
begin
  // waits until OnSyncDone or OnError ended one more sync
  vStart := GetTickCount;
  while ((FEndCount <= aEndCount) or FSync.Busy) and
    (GetTickCount - vStart < 15000) do
  begin
    CheckSynchronize;
    Sleep(5);
  end;
  Result := (FEndCount > aEndCount) and not FSync.Busy;
end;

procedure TFormMain.tmrSnapshotTimer(Sender: TObject);
begin
  tmrSnapshot.Enabled := False;
  FFixture.AddPage(DoPage1);
  FFixture.AddPage(DoPage2);
  txtToken.Text := 'fixture-token';
  FSync.Sync;
  PlannerData.SelectedId := 'ms:evt_review';
  DoShowDetails;
  Application.ProcessMessages;
  DoSnapshot(FSnapshotFile);
  Close;
end;

{ ... truncated, see the full demo at Planner/Delphi/OutlookCalendarSync/frmMain.pas }
```

