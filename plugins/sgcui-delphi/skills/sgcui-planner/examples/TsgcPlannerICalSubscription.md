# TsgcPlannerICalSubscription - Example

Extracted from `frmMain.pas` in the **Planner/Delphi/ICalSubscription** demo: the interface `uses` clause, the `TsgcPlannerICalSubscription` instance declarations and the routines that use them.

API reference: [TsgcPlannerICalSubscription](../reference/api/TsgcPlannerICalSubscription.md)
Source demo: `Planner/Delphi/ICalSubscription` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcPlanner_DateUtils, sgcPlanner_Data, sgcPlanner_View,
  sgcPlanner_Scheduler, sgcPlanner_Scheduler_VCL, sgcPlannerWS_Classes,
  sgcPlannerWS_ICal;

    Subscription: TsgcPlannerICalSubscription;
    FSub: TsgcPlannerICalSubscription;

procedure TFormMain.FormCreate(Sender: TObject);
var
  vArg, vTestArg: string;
  vSnapshot, vTest: Boolean;
begin
  FSub := Subscription;
  vSnapshot := DoFindSwitch('snapshot', vArg) and (vArg <> '');
  vTest := (not vSnapshot) and DoFindSwitch('test', vTestArg);
  // the local items sit in the current week; the self-test and the snapshot
  // use the week of Monday 5 October 2026, the week of the fixture feeds
  if vSnapshot or vTest then
    FBaseDate := EncodeDate(2026, 10, 5)
  else
    FBaseDate := Date - ((DayOfWeek(Date) + 5) mod 7);
  DoLoadLocal;
  Scheduler.Date := FBaseDate;
  Scheduler.ScrollToTime(FBaseDate + EncodeTime(8, 0, 0, 0));
  DoShowInfo;
  // hidden switches used by the build verification, both with the fixture
  // subscription:
  // /snapshot <file.png> refreshes from a local feed file, saves the window
  // to a PNG file (a BMP on Delphi 7) and exits;
  // /test [file.txt] (also -test and --test) refreshes, gets a 304, vetoes
  // an edit and fails on purpose, writes one PASS / FAIL line per check to
  // the file and exits with the failure count
  if vSnapshot then
  begin
    FSnapshotFile := vArg;
    DoUseFixture;
    tmrSnapshot.Enabled := True;
  end
  else if vTest then
  begin
    if vTestArg <> '' then
      FTestFile := vTestArg
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'icalsubscription_test.txt';
    DoUseFixture;
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.DoUseFixture;
begin
  Subscription.Active := False;
  Subscription.Data := nil;
  FFixture := TFixtureICalSubscription.Create(Self);
  FFixture.Data := PlannerData;
  FFixture.OnBeforeRefresh := SubscriptionBeforeRefresh;
  FFixture.OnError := SubscriptionError;
  FFixture.OnImportWarning := SubscriptionImportWarning;
  FFixture.OnRefreshed := SubscriptionRefreshed;
  FSub := FFixture;
end;

function TFormMain.DoApplySettings: Boolean;
var
  vMinutes: Integer;
begin
  Result := Trim(txtURL.Text) <> '';
  if not Result then
  begin
    DoLog('Type the feed URL first (https, http, webcal or webcals)');
    Exit;
  end;
  vMinutes := StrToIntDef(Trim(txtInterval.Text), 15);
  if vMinutes < 1 then
    vMinutes := 1;
  txtInterval.Text := IntToStr(vMinutes);
  // a new URL forgets the ETag of the last import
  FSub.URL := Trim(txtURL.Text);
  FSub.RefreshInterval := vMinutes;
end;

procedure TFormMain.DoShowInfo;
var
  i, vFeed: Integer;
begin
  vFeed := 0;
  for i := 0 to PlannerData.Items.Count - 1 do
    if FSub.IsSubscriptionItem(PlannerData.Items[i]) then
      Inc(vFeed);
  lblInfo.Caption := Format('%d items, %d from the feed',
    [PlannerData.Items.Count, vFeed]);
end;

procedure TFormMain.btnRefreshClick(Sender: TObject);
begin
  if not DoApplySettings then
    Exit;
  // downloads in a worker thread, merges in the main thread
  if not FSub.RefreshAsync then
    DoLog('A refresh is running');
end;

procedure TFormMain.chkAutoClick(Sender: TObject);
begin
  if chkAuto.Checked then
  begin
    if not DoApplySettings then
    begin
      chkAuto.Checked := False;
      Exit;
    end;
    // refreshes at once, then every RefreshInterval minutes while Active
    FSub.Active := True;
    DoLog(Format('Auto refresh every %d minutes', [FSub.RefreshInterval]));
  end
  else if FSub.Active then
  begin
    FSub.Active := False;
    DoLog('Auto refresh off');
  end;
end;

procedure TFormMain.PlannerDataItemChanging(Sender: TObject;
  aItem: TsgcPlannerItem; const aFields: TsgcPlannerItemFields;
  var aAccept: Boolean);
begin
  // a view asks before it commits a drag, a resize or an edit: the feed owns
  // its events, so a local change would be lost at the next refresh
  if chkReadOnly.Checked and (FSub <> nil) and FSub.IsSubscriptionItem(aItem)
  then
  begin
    aAccept := False;
    DoLog(Format('"%s" comes from the feed and is read-only, the change was ' +
      'rejected', [aItem.Title]));
  end;
end;

procedure TFormMain.SubscriptionBeforeRefresh(Sender: TObject);
begin
  DoLog('Refreshing ' + FSub.URL);
end;

procedure TFormMain.SubscriptionError(Sender: TObject; const aError: string);
begin
  Inc(FErrorCount);
  Inc(FEndCount);
  DoLog('Error: ' + aError + ' (the items are unchanged)');
end;

procedure TFormMain.SubscriptionImportWarning(Sender: TObject; aLine: Integer;
  const aMessage: string);
begin
  DoLog(Format('Warning, line %d: %s', [aLine, aMessage]));
end;

procedure TFormMain.SubscriptionRefreshed(Sender: TObject;
  aAdded, aUpdated, aDeleted: Integer);
begin
  FAdded := aAdded;
  FUpdated := aUpdated;
  FDeleted := aDeleted;
  Inc(FEndCount);
  if aAdded + aUpdated + aDeleted = 0 then
    DoLog('Refreshed: no change (or 304 Not Modified)')
  else
    DoLog(Format('Refreshed: %d added, %d updated, %d deleted',
      [aAdded, aUpdated, aDeleted]));
  DoShowInfo;
end;

function TFormMain.DoWaitEnd(aEndCount: Integer): Boolean;
var
  vStart: Cardinal;
begin
  // waits until OnRefreshed or OnError ended one more refresh
  vStart := GetTickCount;
  while ((FEndCount <= aEndCount) or FSub.Busy) and
    (GetTickCount - vStart < 15000) do
  begin
    CheckSynchronize;
    Sleep(5);
  end;
  Result := (FEndCount > aEndCount) and not FSub.Busy;
end;

procedure TFormMain.tmrSnapshotTimer(Sender: TObject);
begin
  tmrSnapshot.Enabled := False;
  FFixture.FileName := ChangeFileExt(FSnapshotFile, '.ics');
  DoSaveText(FFixture.FileName, DoFeedV2);
  txtURL.Text := CS_FIXTURE_URL;
  DoApplySettings;
  FSub.Refresh;
  PlannerData.SelectedId := 'ics:feed-b';
  Application.ProcessMessages;
  DoSnapshot(FSnapshotFile);
  Close;
end;

{ ... truncated, see the full demo at Planner/Delphi/ICalSubscription/frmMain.pas }
```

