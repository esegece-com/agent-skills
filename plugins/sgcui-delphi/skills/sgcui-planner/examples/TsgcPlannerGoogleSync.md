# TsgcPlannerGoogleSync - Example

Extracted from `frmMain.pas` in the **Planner/Delphi/GoogleCalendarSync** demo: the interface `uses` clause, the `TsgcPlannerGoogleSync` instance declarations and the routines that use them.

API reference: [TsgcPlannerGoogleSync](../reference/api/TsgcPlannerGoogleSync.md)
Source demo: `Planner/Delphi/GoogleCalendarSync` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcHTTP, sgcUICore_JSON, sgcPlanner_DateUtils, sgcPlanner_Data,
  sgcPlanner_View, sgcPlanner_Scheduler, sgcPlanner_Scheduler_VCL,
  sgcPlannerWS_Classes, sgcPlannerWS_Google;

    GoogleSync: TsgcPlannerGoogleSync;
    FSync: TsgcPlannerGoogleSync;

procedure TFormMain.FormCreate(Sender: TObject);
var
  vArg: string;
begin
  FSync := GoogleSync;
  cbDirection.ItemIndex := 0;
  cbConflict.ItemIndex := 0;
  Scheduler.Date := Date;
  Scheduler.ScrollToTime(Date + EncodeTime(8, 0, 0, 0));
  DoShowInfo;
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
      FTestFile := ExtractFilePath(ParamStr(0)) + 'googlecalendarsync_test.txt';
    DoUseFixture;
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.DoUseFixture;
begin
  GoogleSync.Active := False;
  GoogleSync.Data := nil;
  FFixture := TFixtureGoogleSync.Create(Self);
  FFixture.Data := PlannerData;
  FFixture.OnConflict := GoogleSyncConflict;
  FFixture.OnError := GoogleSyncError;
  FFixture.OnSyncDone := GoogleSyncSyncDone;
  FSync := FFixture;
  Scheduler.Date := DoBaseDate;
  Scheduler.ScrollToTime(DoBaseDate + EncodeTime(8, 0, 0, 0));
end;

function TFormMain.DoApplySettings: Boolean;
begin
  Result := (Trim(txtClientId.Text) <> '') and
    (Trim(txtClientSecret.Text) <> '');
  if not Result then
  begin
    DoLog('Type the OAuth2 client id and client secret of your Google Cloud ' +
      'project first');
    Exit;
  end;
  // the credentials live only in memory: they are copied from the edits on
  // every sync and are never stored in the form file or on disk
  GoogleClient.GoogleCloudOptions.OAuth2.ClientId := Trim(txtClientId.Text);
  GoogleClient.GoogleCloudOptions.OAuth2.ClientSecret :=
    Trim(txtClientSecret.Text);
  if Trim(txtCalendar.Text) <> '' then
    FSync.CalendarId := Trim(txtCalendar.Text)
  else
    FSync.CalendarId := 'primary';
  if cbDirection.ItemIndex >= 0 then
    FSync.Direction := TsgcPlannerGoogleDirection(cbDirection.ItemIndex);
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
  // the first request opens the browser for the Google consent page; the
  // sync runs in a worker thread and changes the items in the main thread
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

procedure TFormMain.GoogleSyncConflict(Sender: TObject; aItem: TsgcPlannerItem;
  const aEventJSON: string; var aResolution: TsgcPlannerGoogleResolution);
begin
  // the item changed here and in Google since the last sync: the Conflicts
  // list picks the outcome (the default, gcrLastModified, compares the times)
  if cbConflict.ItemIndex >= 0 then
    aResolution := TsgcPlannerGoogleResolution(cbConflict.ItemIndex);
  Inc(FConflictCount);
  DoLog(Format('Conflict: "%s" here, "%s" in Google: %s',
    [aItem.Title, DoJSONValue(aEventJSON, 'summary'),
    CS_RESOLUTIONS[aResolution]]));
end;

procedure TFormMain.GoogleSyncError(Sender: TObject; const aError: string);
begin
  Inc(FErrorCount);
  Inc(FEndCount);
  DoLog('Error: ' + aError);
  DoShowInfo;
end;

procedure TFormMain.GoogleSyncSyncDone(Sender: TObject;
  aPulled, aPushed, aDeleted, aConflicts: Integer);
begin
  FDonePulled := aPulled;
  FDonePushed := aPushed;
  FDoneConflicts := aConflicts;
  Inc(FEndCount);
  DoLog(Format('Sync done: %d pulled, %d pushed, %d deleted, %d conflicts',
    [aPulled, aPushed, aDeleted, aConflicts]));
  DoShowInfo;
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
  FSync.Sync;
  PlannerData.SelectedId := 'g:evt_review';
  Application.ProcessMessages;
  DoSnapshot(FSnapshotFile);
  Close;
end;

{ ... truncated, see the full demo at Planner/Delphi/GoogleCalendarSync/frmMain.pas }
```

