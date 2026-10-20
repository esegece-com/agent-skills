# TsgcPlannerCalDAVSync - Example

Extracted from `frmMain.pas` in the **Planner/Delphi/CalDAVSync** demo: the interface `uses` clause, the `TsgcPlannerCalDAVSync` instance declarations and the routines that use them.

API reference: [TsgcPlannerCalDAVSync](../reference/api/TsgcPlannerCalDAVSync.md)
Source demo: `Planner/Delphi/CalDAVSync` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgc
  sgcPlanner_Data, sgcPlanner_View, sgcPlanner_Scheduler,
  sgcPlanner_Scheduler_VCL, sgcPlannerWS_CalDAV;

    FSync: TsgcPlannerCalDAVSync;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FSync := TsgcPlannerCalDAVSync.Create(Self);
  FSync.Data := PlannerData;
  FSync.OnConflict := OnSyncConflict;
  FSync.OnError := OnSyncError;
  FSync.OnSyncDone := OnSyncDone;
  txtCalendarURL.Hint := 'The URL of the calendar collection, for example:' +
    #13#10'Nextcloud: https://host/remote.php/dav/calendars/<user>/<calendar>/'
    + #13#10'iCloud: https://pNN-caldav.icloud.com/<dsid>/calendars/<calendar>/'
    + #13#10'Fastmail: https://caldav.fastmail.com/dav/calendars/user/<email>/<calendar>/'
    + #13#10'Radicale: http://localhost:5232/<user>/<calendar>/';
  lblExamples.Caption :=
    'Example: https://host/remote.php/dav/calendars/<user>/<calendar>/ ' +
    '(Nextcloud). Hover the URL for iCloud, Fastmail and Radicale.';
  txtUserName.Hint := 'The account of the CalDAV server, sent as Basic ' +
    'authentication';
  cbDirection.ItemIndex := 0;
  cbConflict.ItemIndex := 0;
  cbView.ItemIndex := 1;
  Scheduler.Date := Date;
  Scheduler.ScrollToTime(Date + EncodeTime(8, 0, 0, 0));
  DoShowInfo;
end;

function TFormMain.DoApplySettings: Boolean;
begin
  Result := Trim(txtCalendarURL.Text) <> '';
  if not Result then
  begin
    DoLog('Type the URL of the calendar collection first (hover the edit ' +
      'for examples)');
    Exit;
  end;
  // the credentials live only in memory: they are copied from the edits on
  // every sync and are never stored in the form file or on disk
  FSync.CalendarURL := Trim(txtCalendarURL.Text);
  FSync.UserName := Trim(txtUserName.Text);
  FSync.Password := txtPassword.Text;
  if cbDirection.ItemIndex >= 0 then
    FSync.Direction := TsgcPlannerCalDAVDirection(cbDirection.ItemIndex);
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
  // the sync runs in a worker thread and changes the items in the main thread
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

```

