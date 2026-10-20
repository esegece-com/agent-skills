# TsgcVCLDatePicker - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/Calendar** demo: the interface `uses` clause, the `TsgcVCLDatePicker` instance declarations and the routines that use them.

API reference: [TsgcVCLDatePicker](../reference/api/TsgcVCLDatePicker.md)
Source demo: `Editors/Delphi/Calendar` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcEditors_Types, sgcEditors_VCL, sgcEditors_VCL_Date;

    dtpMin: TsgcVCLDatePicker;
    dtpMax: TsgcVCLDatePicker;

procedure TFormMain.FormCreate(Sender: TObject);
var
  i: Integer;
begin
  for i := 0 to CS_LOCALE_COUNT - 1 do
    cbLocale.Items.Add(CS_LOCALE_TEXTS[i]);
  cbLocale.ItemIndex := 0;
  cbNumbering.ItemIndex := 0;
  // fixed dates, so every run shows the same calendar
  dtpMin.Date := EncodeDate(2026, 10, 1);
  dtpMax.Date := EncodeDate(2027, 3, 31);
  calMain.GoToDate(EncodeDate(2026, 10, 14));
  calMain.Date := EncodeDate(2026, 10, 14);
  cbLocaleChange(nil);
  WeekNumbersChange(nil);
  chkWeekendsClick(nil);
  chkHolidaysClick(nil);
  LimitsChange(nil);
  DoShowSelection;
  memLog.Lines.Clear;
  DoLog('Ready');
  // hidden switches used by the build verification:
  // /snapshot <file.png> selects a range, saves the window and exits;
  // /test [file.txt] (or --test, -test) drives the calendar, writes one
  // PASS / FAIL line per check to the file and exits with the failure count
  if (ParamCount >= 2) and SameText(ParamStr(1), '/snapshot') then
  begin
    FSnapshotFile := ParamStr(2);
    tmrSnapshot.Enabled := True;
  end
  else if (ParamCount >= 1) and (SameText(ParamStr(1), '/test') or
    SameText(ParamStr(1), '--test') or SameText(ParamStr(1), '-test')) then
  begin
    if ParamCount >= 2 then
      FTestFile := ParamStr(2)
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'calendar_test.txt';
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.cbLocaleChange(Sender: TObject);
var
  vSettings: TFormatSettings;
  vIndex: Integer;
begin
  vIndex := cbLocale.ItemIndex;
  if vIndex < 0 then
    vIndex := 0;
{$IF CompilerVersion >= 22}
  vSettings := TFormatSettings.Create(CS_LOCALE_NAMES[vIndex]);
{$ELSE}
  GetLocaleFormatSettings(CS_LOCALE_IDS[vIndex], vSettings);
{$IFEND}
  // the month and day names, and the date format of the pickers, come from
  // the FormatSettings of each control
  calMain.FormatSettings := vSettings;
  dtpMin.FormatSettings := vSettings;
  dtpMax.FormatSettings := vSettings;
  calMain.FirstDayOfWeek := CS_LOCALE_FIRST_DAY[vIndex];
  dtpMin.FirstDayOfWeek := CS_LOCALE_FIRST_DAY[vIndex];
  dtpMax.FirstDayOfWeek := CS_LOCALE_FIRST_DAY[vIndex];
  if Sender <> nil then
    DoLog('Locale: ' + cbLocale.Text);
end;

procedure TFormMain.LimitsChange(Sender: TObject);
begin
  dtpMin.Enabled := chkLimits.Checked;
  dtpMax.Enabled := chkLimits.Checked;
  if chkLimits.Checked then
  begin
    calMain.MinDate := dtpMin.Date;
    calMain.MaxDate := dtpMax.Date;
  end
  else
  begin
    calMain.MinDate := 0;
    calMain.MaxDate := 0;
  end;
end;

procedure TFormMain.DoRunChecks;
var
  vLines: Integer;
begin
  // week numbers, ISO 8601, weeks from Monday
  cbLocale.ItemIndex := 1;
  cbLocaleChange(cbLocale);
  calMain.GoToDate(EncodeDate(2026, 1, 15));
  DoPump(40);
  DoCheck('week numbers are on', calMain.ShowWeekNumbers);
  DoCheck('the first row of January 2026 is ISO week 1',
    calMain.CalendarModel.WeekNumberOfRow(0) = 1);
  calMain.GoToDate(EncodeDate(2026, 12, 15));
  DoPump(40);
  DoCheck('the first row of December 2026 is ISO week 49',
    calMain.CalendarModel.WeekNumberOfRow(0) = 49);
  cbNumbering.ItemIndex := 1;
  WeekNumbersChange(nil);
  DoCheck('the numbering switch selects simple week numbers',
    calMain.WeekNumbering = ewnSimple);
  cbNumbering.ItemIndex := 0;
  WeekNumbersChange(nil);
  // disabled weekends and holidays
  DoCheck('Saturday 2026-10-17 is disabled',
    not calMain.IsDateEnabled(EncodeDate(2026, 10, 17)));
  DoCheck('Sunday 2026-10-18 is disabled',
    not calMain.IsDateEnabled(EncodeDate(2026, 10, 18)));
  DoCheck('Monday 2026-10-19 is enabled',
    calMain.IsDateEnabled(EncodeDate(2026, 10, 19)));
  DoCheck('the holiday 2026-12-25 is disabled',
    not calMain.IsDateEnabled(EncodeDate(2026, 12, 25)));
  DoCheck('Wednesday 2026-12-23 is enabled',
    calMain.IsDateEnabled(EncodeDate(2026, 12, 23)));
  chkWeekends.Checked := False;
  DoCheck('without the weekend rule Saturday is enabled',
    calMain.IsDateEnabled(EncodeDate(2026, 10, 17)));
  chkWeekends.Checked := True;
  // minimum and maximum
  chkLimits.Checked := True;
  DoCheck('the day before the minimum is disabled',
    not calMain.IsDateEnabled(EncodeDate(2026, 9, 30)));
  DoCheck('the day after the maximum is disabled',
    not calMain.IsDateEnabled(EncodeDate(2027, 4, 1)));
  DoCheck('a weekday inside the limits is enabled',
    calMain.IsDateEnabled(EncodeDate(2026, 11, 4)));
  dtpMin.Date := EncodeDate(2026, 11, 2);
  DoCheck('the minimum follows its date picker',
    not calMain.IsDateEnabled(EncodeDate(2026, 10, 28)));
  dtpMin.Date := EncodeDate(2026, 10, 1);
  // single date by mouse; a disabled day is refused
  rbSingle.Checked := True;
  calMain.GoToDate(EncodeDate(2026, 10, 1));
  DoClickDate(EncodeDate(2026, 10, 21));
  DoCheck('a click selects 2026-10-21',
    Trunc(calMain.Date) = Trunc(EncodeDate(2026, 10, 21)));
  DoClickDate(EncodeDate(2026, 10, 17));
  DoCheck('a click on a disabled Saturday keeps the date',
    Trunc(calMain.Date) = Trunc(EncodeDate(2026, 10, 21)));
  // range by mouse
  rbRange.Checked := True;
  DoCheck('the range switch selects range mode',
    (calMain.SelectionMode = esmRange) and
    (calMain.MaxRangeDays = CS_MAX_RANGE_DAYS));
  vLines := memLog.Lines.Count;
  DoClickDate(EncodeDate(2026, 10, 13));
  DoClickDate(EncodeDate(2026, 10, 16));
  DoCheck('two clicks select 2026-10-13 to 2026-10-16',
    (Trunc(calMain.RangeStart) = Trunc(EncodeDate(2026, 10, 13))) and
    (Trunc(calMain.RangeEnd) = Trunc(EncodeDate(2026, 10, 16))));
  DoCheck('the range is logged', memLog.Lines.Count > vLines);
  DoCheck('the selection label shows the range',
    Pos('2026-10-16', lblSelection.Caption) > 0);
  rbSingle.Checked := True;
  // locale switch
  cbLocale.ItemIndex := 1;
  cbLocaleChange(cbLocale);
  DoCheck('German month names', calMain.CalendarModel.Locale.LongMonthNames
    [10] = 'Oktober');
  DoCheck('German weeks start on Monday',
    calMain.FirstDayOfWeek = efdMonday);
  cbLocale.ItemIndex := 2;
  cbLocaleChange(cbLocale);
  DoCheck('Spanish month names',
    AnsiLowerCase(calMain.CalendarModel.Locale.LongMonthNames[10])
    = 'octubre');
  cbLocale.ItemIndex := 0;
  cbLocaleChange(cbLocale);
  DoCheck('English month names', calMain.CalendarModel.Locale.LongMonthNames
    [10] = 'October');
  DoCheck('English (United States) weeks start on Sunday',
    calMain.FirstDayOfWeek = efdSunday);
end;

```

