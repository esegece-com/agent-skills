# TsgcPlannerICalendar - Example

Extracted from `frmMain.pas` in the **Planner/Delphi/ICalendarSync** demo: the interface `uses` clause, the `TsgcPlannerICalendar` instance declarations and the routines that use them.

API reference: [TsgcPlannerICalendar](../reference/api/TsgcPlannerICalendar.md)
Source demo: `Planner/Delphi/ICalendarSync` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcPlanner_DateUtils, sgcPlanner_Data, sgcPlanner_View,
  sgcPlanner_Scheduler, sgcPlanner_Scheduler_VCL, sgcPlanner_ICal;

    ICal: TsgcPlannerICalendar;

procedure TFormMain.DoApplyOptions;
begin
  if rbMerge.Checked then
    ICal.ImportMode := pimMerge
  else
    ICal.ImportMode := pimReplace;
  ICal.ExportUTC := chkUTC.Checked;
end;

procedure TFormMain.DoImportText(const aText: string);
begin
  DoApplyOptions;
  lstWarnings.Items.Clear;
  ICal.ImportFromString(aText);
  memText.Lines.Text := aText;
  lblText.Caption := ' Imported calendar';
  DoShowInfo;
end;

procedure TFormMain.DoShowInfo;
begin
  lblInfo.Caption := Format('%d items, %d resources, %d warnings',
    [PlannerData.Items.Count, PlannerData.Resources.Count, ICal.WarningCount]);
end;

procedure TFormMain.btnImportClick(Sender: TObject);
var
  oLines: TStringList;
begin
  if dlgOpen.Execute then
  begin
    DoApplyOptions;
    lstWarnings.Items.Clear;
    ICal.ImportFromFile(dlgOpen.FileName);
    oLines := TStringList.Create;
    try
      oLines.LoadFromFile(dlgOpen.FileName);
      memText.Lines.Assign(oLines);
    finally
      oLines.Free;
    end;
    lblText.Caption := ' ' + ExtractFileName(dlgOpen.FileName);
    DoShowInfo;
  end;
end;

procedure TFormMain.btnExportClick(Sender: TObject);
begin
  DoApplyOptions;
  memText.Lines.Text := ICal.ExportToString;
  lblText.Caption := ' Exported calendar';
  if dlgSave.Execute then
    ICal.ExportToFile(dlgSave.FileName);
end;

procedure TFormMain.ICalImportWarning(Sender: TObject; aLine: Integer;
  const aMessage: string);
begin
  lstWarnings.Items.Add(Format('line %d: %s', [aLine, aMessage]));
end;

procedure TFormMain.DoRunTest;
var
  vSaved: TsgcPlannerNowFunc;
  vText, vText2, vFile, vSnapshot: string;
  vCopy: TsgcPlannerData;
  vCopyICal: TsgcPlannerICalendar;
  vItem: TsgcPlannerItem;
  vRaised: Boolean;
  vCount: Integer;
begin
  FTestLines := TStringList.Create;
  vSaved := sgcPlannerNow;
  sgcPlannerNow := DoFrozenNow;
  try
    FTestFailed := 0;
    // 1. export
    rbReplace.Checked := True;
    chkUTC.Checked := False;
    DoApplyOptions;
    vText := ICal.ExportToString;
    DoCheck('the export is a VCALENDAR', (Pos('BEGIN:VCALENDAR', vText) = 1) and
      (Pos('END:VCALENDAR', vText) > 0));
    DoCheck('every item is a VEVENT', DoCount('BEGIN:VEVENT', vText) = 4);
    DoCheck('the series keeps its RRULE',
      Pos('RRULE:FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR', vText) > 0);
    DoCheck('the all-day item is a DATE value',
      Pos('DTSTART;VALUE=DATE:20261009', vText) > 0);
    DoCheck('a floating local time without ExportUTC',
      Pos('DTSTART:20261007T140000' + CS_CRLF, vText) > 0);

    // 2. round trip into a second data object
    vCopy := TsgcPlannerData.Create(nil);
    vCopyICal := TsgcPlannerICalendar.Create(nil);
    try
      vCopyICal.Data := vCopy;
      vCopyICal.ExportUTC := False;
      vCopyICal.ImportFromString(vText);
      vItem := vCopy.FindItem('review');
      DoCheck('the import reads every VEVENT', vCopy.Items.Count = 4);
      DoCheck('UID, SUMMARY, DTSTART and DTEND round trip', (vItem <> nil) and
        (vItem.Title = 'Design review') and
        (Abs(vItem.Start - DoAt(2, 14, 0)) < 1 / 86400) and
        (Abs(vItem.Finish - DoAt(2, 15, 0)) < 1 / 86400));
      DoCheck('the series and the all-day item round trip',
        (vCopy.FindItem('standup') <> nil) and
        (vCopy.FindItem('standup').RecurrenceRule <> '') and
        (vCopy.FindItem('release') <> nil) and vCopy.FindItem('release').AllDay);
      vText2 := vCopyICal.ExportToString;
      DoCheck('a second export gives the same text', vText2 = vText);
    finally
      vCopyICal.Free;
      vCopy.Free;
    end;

    // 3. merge: the same UID updates, the others are added
    rbMerge.Checked := True;
    DoImportText(DoTeamCalendar);
    vItem := PlannerData.FindItem('review');
    DoCheck('merge keeps the local items and adds the new ones',
      (PlannerData.Items.Count = 6) and (PlannerData.FindItem('planning') <> nil)
      and (PlannerData.FindItem('team-lunch') <> nil));
    DoCheck('merge updates the item with the same UID', (vItem <> nil) and
      (vItem.Title = 'Design review (moved by the team)') and
      (Abs(vItem.Start - DoAt(3, 11, 0)) < 1 / 86400));
    DoCheck('DESCRIPTION is read into Notes',
      (PlannerData.FindItem('customer-call') <> nil) and
      (PlannerData.FindItem('customer-call').Notes =
      'Quarterly review with the customer'));
    DoCheck('RESOURCES are matched by name',
      (PlannerData.FindItem('team-lunch') <> nil) and
      (PlannerData.FindItem('team-lunch').ResourceCount = 2) and
      (PlannerData.Resources.Count = 2));

    // 4. replace: the file is the new item list, the resources stay
    btnResetClick(nil);
    rbReplace.Checked := True;
    DoImportText(DoTeamCalendar);
    DoCheck('replace loads only the file', (PlannerData.Items.Count = 3) and
      (PlannerData.FindItem('planning') = nil));
    DoCheck('replace keeps the resources', PlannerData.Resources.Count = 2);

    // 5. text that is not a calendar changes nothing
    vCount := PlannerData.Items.Count;
    vRaised := False;
    try
      ICal.ImportFromString('this is not a calendar');
    except
      on E: EsgcPlannerError do
        vRaised := True;
    end;
    DoCheck('text without BEGIN:VCALENDAR raises EsgcPlannerError', vRaised);
    DoCheck('a failed import leaves the data unchanged',
      PlannerData.Items.Count = vCount);

    // 6. warnings
    lstWarnings.Items.Clear;
    ICal.ImportFromString('BEGIN:VCALENDAR' + CS_CRLF + 'VERSION:2.0' + CS_CRLF
      + 'BEGIN:VEVENT' + CS_CRLF + 'UID:mars' + CS_CRLF +
      'DTSTART;TZID=Mars/Olympus:20261007T090000' + CS_CRLF +
      'DTEND;TZID=Mars/Olympus:20261007T100000' + CS_CRLF +
      'SUMMARY:Rover check' + CS_CRLF + 'END:VEVENT' + CS_CRLF + 'END:VCALENDAR'
      + CS_CRLF);
    DoCheck('an unknown TZID raises OnImportWarning', (ICal.WarningCount > 0)
      and (lstWarnings.Items.Count = ICal.WarningCount));
    DoCheck('the event with the unknown TZID is still read',
      PlannerData.FindItem('mars') <> nil);

    // 7. files
    btnResetClick(nil);
    vFile := ChangeFileExt(FTestFile, '.ics');
    ICal.ExportToFile(vFile);
    PlannerData.Clear;
    ICal.ImportMode := pimReplace;
    ICal.ImportFromFile(vFile);
    DoCheck('ExportToFile and ImportFromFile round trip',
      FileExists(vFile) and (PlannerData.Items.Count = 4));
    DoCheck('the scheduler shows the data', Scheduler.Data = PlannerData);

    // 8. the window snapshot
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
    sgcPlannerNow := vSaved;
    FTestLines.Free;
    FTestLines := nil;
  end;
  ExitCode := FTestFailed;
end;

```

