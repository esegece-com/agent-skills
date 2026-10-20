# TsgcPlannerData - Example

Extracted from `frmMain.pas` in the **Planner/Delphi/CalDAVSync** demo: the interface `uses` clause, the `TsgcPlannerData` instance declarations and the routines that use them.

API reference: [TsgcPlannerData](../reference/api/TsgcPlannerData.md)
Source demo: `Planner/Delphi/CalDAVSync` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgc
  sgcPlanner_Data, sgcPlanner_View, sgcPlanner_Scheduler,
  sgcPlanner_Scheduler_VCL, sgcPlannerWS_CalDAV;

    PlannerData: TsgcPlannerData;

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

procedure TFormMain.DoShowInfo;
begin
  if FSync.LastSyncTime > 0 then
    lblInfo.Caption := Format('%d items, last sync %s',
      [PlannerData.Items.Count, FormatDateTime('hh:nn:ss', FSync.LastSyncTime)])
  else
    lblInfo.Caption := Format('%d items, not synced yet',
      [PlannerData.Items.Count]);
end;

procedure TFormMain.btnNewEventClick(Sender: TObject);
var
  vItem: TsgcPlannerItem;
begin
  // a local item: the next sync creates its resource on the server
  PlannerData.BeginUpdate;
  try
    vItem := PlannerData.AddItem('');
    vItem.Title := 'New event';
    vItem.Start := Trunc(Scheduler.Date) + EncodeTime(15, 0, 0, 0);
    vItem.Finish := vItem.Start + EncodeTime(1, 0, 0, 0);
    vItem.ReminderMinutes := 15;
  finally
    PlannerData.EndUpdate;
  end;
  PlannerData.SelectedId := vItem.Id;
  DoLog(Format('"%s" added on %s (%s, %s); the next sync creates it on ' +
    'the server', [vItem.Title, FormatDateTime('ddddd hh:nn', vItem.Start),
    DoTimeZoneText(vItem.TimeZone), DoReminderText(vItem.ReminderMinutes)]));
  DoShowInfo;
end;

procedure TFormMain.OnSyncDone(Sender: TObject;
  aPulled, aPushed, aDeleted, aConflicts: Integer);
var
  i: Integer;
  oItem: TsgcPlannerItem;
begin
  DoLog(Format('Sync done: %d pulled, %d pushed, %d deleted, %d conflicts',
    [aPulled, aPushed, aDeleted, aConflicts]));
  // the time zone and the reminder of every item, as read from the server
  if aPulled > 0 then
    for i := 0 to PlannerData.Items.Count - 1 do
    begin
      oItem := PlannerData.Items[i];
      DoLog(Format('  %s  "%s" (%s, %s)', [FormatDateTime('ddddd hh:nn',
        oItem.Start), oItem.Title, DoTimeZoneText(oItem.TimeZone),
        DoReminderText(oItem.ReminderMinutes)]));
    end;
  DoShowInfo;
end;

```

