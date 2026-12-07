# TsgcVCLTimeSpanEdit - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/TimeSpan** demo: the interface `uses` clause, the `TsgcVCLTimeSpanEdit` instance declarations and the routines that use them.

API reference: [TsgcVCLTimeSpanEdit](../reference/api/TsgcVCLTimeSpanEdit.md)
Source demo: `Editors/Delphi/TimeSpan` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls,
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcEditors_TimeSpan, sgcEditors_VCL,
  sgcEditors_VCL_TimeSpan;

    FTimer: TsgcVCLTimeSpanEdit;
    FSla: TsgcVCLTimeSpanEdit;
    FAdjust: TsgcVCLTimeSpanEdit;
    FSelected: TsgcVCLTimeSpanEdit;

procedure TFormMain.FormCreate(Sender: TObject);
var
  i: Integer;
begin
  FChecks[0] := chkDays;
  FChecks[1] := chkHours;
  FChecks[2] := chkMinutes;
  FChecks[3] := chkSeconds;
  FChecks[4] := chkMilliseconds;
  FChecks[5] := chkNegative;
  FChecks[6] := chkButtons;
  FCheckLabels[0] := lblDays;
  FCheckLabels[1] := lblHours;
  FCheckLabels[2] := lblMinutes;
  FCheckLabels[3] := lblSeconds;
  FCheckLabels[4] := lblMilliseconds;
  FCheckLabels[5] := lblNegative;
  FCheckLabels[6] := lblButtons;
  for i := 0 to CS_CHECK_COUNT - 1 do
    FCheckLabels[i].Tag := i;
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

function TFormMain.DoAddEdit(aIndex, aTop: Integer): TsgcVCLTimeSpanEdit;
begin
  Result := TsgcVCLTimeSpanEdit.Create(Self);
  Result.Parent := pnlCard;
  Result.SetBounds(20, aTop, 220, 30);
  Result.TabOrder := aIndex;
  Result.OnChange := OnEditChange;
  Result.OnEnter := OnEditEnter;
  FEdits[aIndex] := Result;
end;

function TFormMain.DoEditName(aEdit: TsgcVCLTimeSpanEdit): string;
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

procedure TFormMain.DoSelect(aEdit: TsgcVCLTimeSpanEdit);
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
    lblSelected.Caption := 'Selected: ' + DoEditName(FSelected);
    if FSelected.DisplayFormat = tsdUnits then
      cbFormat.ItemIndex := 1
    else
      cbFormat.ItemIndex := 0;
    vSegments := FSelected.Segments;
    chkDays.Checked := tssDays in vSegments;
    chkHours.Checked := tssHours in vSegments;
    chkMinutes.Checked := tssMinutes in vSegments;
    chkSeconds.Checked := tssSeconds in vSegments;
    chkMilliseconds.Checked := tssMilliseconds in vSegments;
    chkNegative.Checked := FSelected.AllowNegative;
    chkButtons.Checked := FSelected.ShowButtons;
    if FSelected.MaxValue = 0 then
      vMax := 'no upper limit'
    else
      vMax := IntToStr(FSelected.MaxValue) + ' ms';
    lblRange.Caption := 'MinValue ' + IntToStr(FSelected.MinValue) +
      ' ms, MaxValue ' + vMax;
    lblText.Caption := 'Text: ' + FSelected.TimeSpanModel.Text;
  finally
    FUpdating := False;
  end;
end;

procedure TFormMain.DoShowValue(aEdit: TsgcVCLTimeSpanEdit);
begin
  lblStatus.Caption := DoEditName(aEdit) + ': Value ' + IntToStr(aEdit.Value)
    + ' ms, Days ' + IntToStr(aEdit.Days) + ', Hours ' + IntToStr(aEdit.Hours)
    + ', Minutes ' + IntToStr(aEdit.Minutes) + ', Seconds ' +
    IntToStr(aEdit.Seconds) + ', Milliseconds ' + IntToStr(aEdit.Milliseconds);
  if aEdit = FSelected then
    lblText.Caption := 'Text: ' + aEdit.TimeSpanModel.Text;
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

procedure TFormMain.chkSettingClick(Sender: TObject);
var
  vSegments: TsgcTimeSpanSegments;
begin
  if FUpdating or (FSelected = nil) then
    Exit;
  vSegments := [];
  if chkDays.Checked then
    Include(vSegments, tssDays);
  if chkHours.Checked then
    Include(vSegments, tssHours);
  if chkMinutes.Checked then
    Include(vSegments, tssMinutes);
  if chkSeconds.Checked then
    Include(vSegments, tssSeconds);
  if chkMilliseconds.Checked then
    Include(vSegments, tssMilliseconds);
  // Segments is never empty: an empty set keeps the current segments
  if vSegments <> [] then
    FSelected.Segments := vSegments;
  FSelected.AllowNegative := chkNegative.Checked;
  FSelected.ShowButtons := chkButtons.Checked;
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
  DoShowValue(Sender as TsgcVCLTimeSpanEdit);
end;

procedure TFormMain.OnEditEnter(Sender: TObject);
begin
  DoSelect(Sender as TsgcVCLTimeSpanEdit);
  DoShowValue(FSelected);
end;

```

