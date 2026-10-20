# TsgcFMXMonthCalendar - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/GalleryFMX** demo: the interface `uses` clause, the `TsgcFMXMonthCalendar` instance declarations and the routines that use them.

API reference: [TsgcFMXMonthCalendar](../reference/api/TsgcFMXMonthCalendar.md)
Source demo: `Editors/Delphi/GalleryFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes, System.Math,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Objects, FMX.Layouts, FMX.ListBox, FMX.Memo,
{$IFDEF DXE8}
  FMX.ScrollBox,
{$ENDIF}
{$IFDEF DXE7}
  FMX.Controls.Presentation,
{$ENDIF}
  FMX.Edit, FMX.DateTimeCtrls,
  // sgc
  sgcUICore_Theme, sgcUICore_AI, sgcUICore_AI_SmartPaste,
  sgcUICore_SmartPaste_FMX, sgcEditors_Types, sgcEditors_FMX,
  sgcEditors_FMX_Date, sgcEditors_FMX_Value, sgcEditors_FMX_Color,
  sgcEditors_FMX_Token, sgcEditors_Button, sgcEditors_FMX_Button,
  sgcEditors_FMX_Mask, sgcEditors_FMX_Lookup, sgcEditors_FMX_Memo,
  sgcEditors_CheckGroup, sgcEditors_FMX_CheckGroup, sgcEditors_RadioGroup,
  sgcEditors_FMX_RadioGroup, sgcUICore_Font;

    calMonth: TsgcFMXMonthCalendar;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  cbTheme.Items.Add('Light');
  cbTheme.Items.Add('Dark');
  // fixed values, so every run shows the same gallery
  calMonth.GoToDate(EncodeDate(2026, 10, 14));
  calMonth.Date := EncodeDate(2026, 10, 14);
  dtpDate.Date := EncodeDate(2026, 10, 14);
  tmpTime.Time := EncodeTime(9, 30, 0, 0);
  dtpDateTime.DateTime := EncodeDate(2026, 10, 14) + EncodeTime(14, 0, 0, 0);
  clrAccent.SelectedColor := $FF2A78D6;
  curPrice.Value := 1250.5;
  lkpCity.KeyValue := 'MAD';
  // the check group shows its Value in the format picked in the combo box
  cbValueFormat.Items.Add('cgvfStates');
  cbValueFormat.Items.Add('cgvfIndices');
  cbValueFormat.Items.Add('cgvfCaptions');
  cbValueFormat.Items.Add('cgvfValues');
  cbValueFormat.Items.Add('cgvfInteger');
  cbValueFormat.ItemIndex := Ord(chkStatus.ValueFormat);
  chkStatus.Height := Max(chkStatus.Height,
    chkStatus.CheckGroupModel.PreferredHeight);
  DoShowCheckValue;
  // a colour swatch on every status item (ARGB, 0 = no swatch)
  chkStatus.Items[0].Color := $FF2A78D6;
  chkStatus.Items[1].Color := $FFF0A30A;
  chkStatus.Items[2].Color := $FF8E5CD9;
  chkStatus.Items[3].Color := $FFD64545;
  chkStatus.Items[4].Color := $FF2E9E5B;
  chkStatus.Items[5].Color := $FF8A8F98;
  // the radio group shows the picked size under it
  rdgSize.Height := Max(rdgSize.Height,
    rdgSize.RadioGroupModel.PreferredHeight);
  DoShowRadioValue;
  // the Font combo box sets the default font of every sgcUI control
  cbFont.Items.Add('Default');
  cbFont.Items.Add('Segoe UI Variable Text');
  cbFont.Items.Add('Segoe UI Variable Display');
  cbFont.Items.Add('Arial');
  cbFont.ItemIndex := 0;
  // the booking form of the Smart Paste section
  cboRoom.Items.Add('Single');
  cboRoom.Items.Add('Double');
  cboRoom.Items.Add('Twin');
  cboRoom.Items.Add('Suite');
  cboRoom.ItemIndex := 1;
  dteArrival.Date := EncodeDate(2026, 10, 14);
  tmpCheckIn.Time := EncodeTime(15, 0, 0, 0);
  DoSelectProvider;
  cbTheme.ItemIndex := CS_THEME_LIGHT;
  DoApplyTheme(utLight);
  memLog.Lines.Clear;
  DoLog('Ready: ' + IntToStr(EditorCount) + ' editors');
  // hidden switches used by the build verification (Windows):
  // /snapshot <file.png> saves the window to a PNG file and exits;
  // /test [file.txt] (or --test, -test) drives the editors, writes one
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
      FTestFile := ExtractFilePath(ParamStr(0)) + 'galleryfmx_test.txt';
    tmrTest.Enabled := True;
  end;
end;

function TFormMain.DoValueText(aEditor: TsgcFMXCustomEditor): string;
begin
  if aEditor is TsgcFMXMonthCalendar then
    Result := DateToStr(TsgcFMXMonthCalendar(aEditor).Date)
  else if aEditor is TsgcFMXCustomDatePicker then
  begin
    if TsgcFMXCustomDatePicker(aEditor).IsEmpty then
      Result := '(empty)'
    else if aEditor is TsgcFMXTimePicker then
      Result := TimeToStr(TsgcFMXTimePicker(aEditor).Time)
    else if aEditor is TsgcFMXDateTimePicker then
      Result := DateTimeToStr(TsgcFMXDateTimePicker(aEditor).DateTime)
    else
      Result := DateToStr(TsgcFMXDatePicker(aEditor).Date);
  end
  else if aEditor is TsgcFMXRangeSlider then
    Result := FormatFloat('0.##', TsgcFMXRangeSlider(aEditor).Value) + ' .. ' +
      FormatFloat('0.##', TsgcFMXRangeSlider(aEditor).EndValue)
  else if aEditor is TsgcFMXRating then
    Result := FormatFloat('0.##', TsgcFMXRating(aEditor).Value)
  else if aEditor is TsgcFMXSpinEdit then
  begin
    if TsgcFMXSpinEdit(aEditor).IsEmpty then
      Result := '(empty)'
    else
      Result := FormatFloat('0.##', TsgcFMXSpinEdit(aEditor).Value);
  end
  else if aEditor is TsgcFMXColorPicker then
    Result := '#' + IntToHex(TsgcFMXColorPicker(aEditor).SelectedColor and
      $FFFFFF, 6)
  else if aEditor is TsgcFMXTokenEdit then
    Result := TsgcFMXTokenEdit(aEditor).Tokens.CommaText
  else if aEditor is TsgcFMXCurrencyEdit then
    Result := FormatFloat('0.00', TsgcFMXCurrencyEdit(aEditor).Value)
  else if aEditor is TsgcFMXLookupEdit then
    Result := TsgcFMXLookupEdit(aEditor).KeyValue + ' ' +
      TsgcFMXLookupEdit(aEditor).Text
  else if aEditor is TsgcFMXMaskEdit then
    Result := TsgcFMXMaskEdit(aEditor).EditText
  else if aEditor is TsgcFMXButtonEdit then
    Result := TsgcFMXButtonEdit(aEditor).Text
  else if aEditor is TsgcFMXMemo then
    Result := Format('%d characters', [Length(TsgcFMXMemo(aEditor).Text)])
  else if aEditor is TsgcFMXCheckGroup then
    Result := TsgcFMXCheckGroup(aEditor).Value
  else if aEditor is TsgcFMXRadioGroup then
    Result := TsgcFMXRadioGroup(aEditor).Value
  else
    Result := '';
end;

procedure TFormMain.calMonthSelect(Sender: TObject);
begin
  DoLog('calMonth.OnSelect: ' + DateToStr(calMonth.Date));
end;

procedure TFormMain.DoClickDate(aDate: TDateTime);
var
  i: Integer;
  vRect: TsgcUIRect;
  vScale, vX, vY: Single;
begin
  // the model lays out in logical pixels at its last render size
  DoPump(60);
  if calMonth.CalendarModel.Width <= 0 then
    Exit;
  vScale := calMonth.Width / calMonth.CalendarModel.Width;
  for i := 0 to calMonth.CalendarModel.CellCount - 1 do
    if Trunc(calMonth.CalendarModel.CellDate(i)) = Trunc(aDate) then
    begin
      vRect := calMonth.CalendarModel.CellRect(i);
      vX := (vRect.Left + vRect.Right) / 2 * vScale;
      vY := (vRect.Top + vRect.Bottom) / 2 * vScale;
      TsgcEditorAccess(calMonth).MouseDown(TMouseButton.mbLeft,
        [ssLeft], vX, vY);
      TsgcEditorAccess(calMonth).MouseUp(TMouseButton.mbLeft, [], vX, vY);
      DoPump(30);
      Exit;
    end;
end;

{ ... truncated, see the full demo at Editors/Delphi/GalleryFMX/frmMain.pas }
```

