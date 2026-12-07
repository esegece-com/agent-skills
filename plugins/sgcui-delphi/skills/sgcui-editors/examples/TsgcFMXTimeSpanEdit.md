# TsgcFMXTimeSpanEdit - Example

Extracted from `frmMain.pas` in the **Editors/FMX/TimeSpan** demo: the interface `uses` clause, the `TsgcFMXTimeSpanEdit` instance declarations and the routines that use them.

API reference: [TsgcFMXTimeSpanEdit](../reference/api/TsgcFMXTimeSpanEdit.md)
Source demo: `Editors/FMX/TimeSpan` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.StdCtrls, FMX.Objects,
  FMX.Layouts, FMX.ListBox, FMX.Graphics, FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcEditors_TimeSpan, sgcEditors_FMX,
  sgcEditors_FMX_TimeSpan;

    FTimer: TsgcFMXTimeSpanEdit;
    FSla: TsgcFMXTimeSpanEdit;
    FAdjust: TsgcFMXTimeSpanEdit;
    FSelected: TsgcFMXTimeSpanEdit;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FChecks[0] := chkDays;
  FChecks[1] := chkHours;
  FChecks[2] := chkMinutes;
  FChecks[3] := chkSeconds;
  FChecks[4] := chkMilliseconds;
  FChecks[5] := chkNegative;
  FChecks[6] := chkButtons;
  FUpdating := True;
  try
    // task timer: the clock format, hours, minutes and seconds (the default)
    FTimer := DoAddEdit(0, 66);
    FTimer.DisplayFormat := tsdClock;
    FTimer.Segments := [tssHours, tssMinutes, tssSeconds];
    // SLA response target: the units format, between 15 minutes and 5 days
    FSla := DoAddEdit(1, 140);
    FSla.DisplayFormat := tsdUnits;
    FSla.Segments := [tssDays, tssHours, tssMinutes];
    FSla.MinValue := 15 * CS_MS_MINUTE;
    FSla.MaxValue := 5 * CS_MS_DAY;
    FSla.Increment := 5;
    // clock adjustment: AllowNegative, from -8 hours to +8 hours
    FAdjust := DoAddEdit(2, 214);
    FAdjust.AllowNegative := True;
    FAdjust.Segments := [tssHours, tssMinutes];
    FAdjust.MinValue := -8 * CS_MS_HOUR;
    FAdjust.MaxValue := 8 * CS_MS_HOUR;
    DoDefaults;
  finally
    FUpdating := False;
  end;
  cbTheme.ItemIndex := 1;
  DoApplyTheme(utLight);
  DoSelect(FTimer);
  DoShowValue(FTimer);
end;

function TFormMain.DoAddEdit(aIndex: Integer; aTop: Single)
  : TsgcFMXTimeSpanEdit;
begin
  Result := TsgcFMXTimeSpanEdit.Create(Self);
  Result.Parent := rctCard;
  Result.SetBounds(20, aTop, 220, 30);
  Result.TabOrder := aIndex;
  Result.OnChange := OnEditChange;
  Result.OnEnter := OnEditEnter;
  FEdits[aIndex] := Result;
end;

function TFormMain.DoEditName(aEdit: TsgcFMXTimeSpanEdit): string;
begin
  if aEdit = FSla then
    Result := 'SLA response target'
  else if aEdit = FAdjust then
    Result := 'Clock adjustment'
  else
    Result := 'Task timer';
end;

procedure TFormMain.DoDefaults;
begin
  // 1 hour 25 minutes 30 seconds, 4 hours, minus 30 minutes
  FTimer.Value := CS_MS_HOUR + 25 * CS_MS_MINUTE + 30 * 1000;
  FSla.Value := 4 * CS_MS_HOUR;
  FAdjust.Value := -30 * CS_MS_MINUTE;
end;

procedure TFormMain.DoSelect(aEdit: TsgcFMXTimeSpanEdit);
begin
  FSelected := aEdit;
  DoShowSettings;
end;

procedure TFormMain.DoShowSettings;
var
  vSegments: TsgcTimeSpanSegments;
  vMax: string;
begin
  if FSelected = nil then
    Exit;
  FUpdating := True;
  try
    lblSelected.Text := 'Selected: ' + DoEditName(FSelected);
    if FSelected.DisplayFormat = tsdUnits then
      cbFormat.ItemIndex := 1
    else
      cbFormat.ItemIndex := 0;
    vSegments := FSelected.Segments;
    chkDays.IsChecked := tssDays in vSegments;
    chkHours.IsChecked := tssHours in vSegments;
    chkMinutes.IsChecked := tssMinutes in vSegments;
    chkSeconds.IsChecked := tssSeconds in vSegments;
    chkMilliseconds.IsChecked := tssMilliseconds in vSegments;
    chkNegative.IsChecked := FSelected.AllowNegative;
    chkButtons.IsChecked := FSelected.ShowButtons;
    if FSelected.MaxValue = 0 then
      vMax := 'no upper limit'
    else
      vMax := IntToStr(FSelected.MaxValue) + ' ms';
    lblRange.Text := 'MinValue ' + IntToStr(FSelected.MinValue) +
      ' ms, MaxValue ' + vMax;
    lblText.Text := 'Text: ' + FSelected.TimeSpanModel.Text;
  finally
    FUpdating := False;
  end;
end;

procedure TFormMain.DoShowValue(aEdit: TsgcFMXTimeSpanEdit);
begin
  lblStatus.Text := DoEditName(aEdit) + ': Value ' + IntToStr(aEdit.Value) +
    ' ms, Days ' + IntToStr(aEdit.Days) + ', Hours ' + IntToStr(aEdit.Hours) +
    ', Minutes ' + IntToStr(aEdit.Minutes) + ', Seconds ' +
    IntToStr(aEdit.Seconds) + ', Milliseconds ' + IntToStr(aEdit.Milliseconds);
  if aEdit = FSelected then
    lblText.Text := 'Text: ' + aEdit.TimeSpanModel.Text;
end;

procedure TFormMain.btnAddClick(Sender: TObject);
begin
  // a value set from code is clamped to MinValue and MaxValue
  if FSelected <> nil then
    FSelected.Value := FSelected.Value + 15 * CS_MS_MINUTE;
end;

procedure TFormMain.cbFormatChange(Sender: TObject);
begin
  if FUpdating or (FSelected = nil) then
    Exit;
  if cbFormat.ItemIndex = 1 then
    FSelected.DisplayFormat := tsdUnits
  else
    FSelected.DisplayFormat := tsdClock;
  DoShowSettings;
end;

procedure TFormMain.chkSettingChange(Sender: TObject);
var
  vSegments: TsgcTimeSpanSegments;
begin
  if FUpdating or (FSelected = nil) then
    Exit;
  vSegments := [];
  if chkDays.IsChecked then
    Include(vSegments, tssDays);
  if chkHours.IsChecked then
    Include(vSegments, tssHours);
  if chkMinutes.IsChecked then
    Include(vSegments, tssMinutes);
  if chkSeconds.IsChecked then
    Include(vSegments, tssSeconds);
  if chkMilliseconds.IsChecked then
    Include(vSegments, tssMilliseconds);
  // Segments is never empty: an empty set keeps the current segments
  if vSegments <> [] then
    FSelected.Segments := vSegments;
  FSelected.AllowNegative := chkNegative.IsChecked;
  FSelected.ShowButtons := chkButtons.IsChecked;
  DoShowSettings;
end;

procedure TFormMain.tmrTaskTimer(Sender: TObject);
begin
  FTimer.Value := FTimer.Value + 1000;
end;

procedure TFormMain.OnEditChange(Sender: TObject);
begin
  if FUpdating then
    Exit;
  DoShowValue(Sender as TsgcFMXTimeSpanEdit);
end;

procedure TFormMain.OnEditEnter(Sender: TObject);
begin
  DoSelect(Sender as TsgcFMXTimeSpanEdit);
  DoShowValue(FSelected);
end;

```

