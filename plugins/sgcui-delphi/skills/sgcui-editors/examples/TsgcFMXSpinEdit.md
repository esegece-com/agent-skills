# TsgcFMXSpinEdit - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/GalleryFMX** demo: the interface `uses` clause, the `TsgcFMXSpinEdit` instance declarations and the routines that use them.

API reference: [TsgcFMXSpinEdit](../reference/api/TsgcFMXSpinEdit.md)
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

    spnQuantity: TsgcFMXSpinEdit;
    spnGuests: TsgcFMXSpinEdit;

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

procedure TFormMain.DoKey(aEditor: TsgcFMXCustomEditor; aKey: Word);
var
  vKey: Word;
  vChar: WideChar;
begin
  vKey := aKey;
  vChar := #0;
  // the spin edit takes its keys in the inner edit
  if aEditor is TsgcFMXSpinEdit then
    TsgcEditorAccess(aEditor).DoInnerEditKeyDown(vKey, vChar, [])
  else
    TsgcEditorAccess(aEditor).KeyDown(vKey, vChar, []);
  vKey := aKey;
  vChar := #0;
  TsgcEditorAccess(aEditor).KeyUp(vKey, vChar, []);
  DoPump(30);
end;

procedure TFormMain.DoRunChecks;
var
  i, vLines: Integer;
  vAll: Boolean;
  vFile: string;
begin
  DoCheck('the gallery holds the seventeen editors and the three of the ' +
    'Smart Paste form', EditorCount = 20);
  // theme switch
  cbTheme.ItemIndex := CS_THEME_DARK;
  cbThemeChange(nil);
  DoPump(20);
  vAll := True;
  for i := 0 to EditorCount - 1 do
    if EditorAt(i).Theme <> utDark then
      vAll := False;
  DoCheck('the dark theme reaches every editor', vAll);
  DoCheck('the dark theme colours the window',
    rctRoot.Fill.Color = TAlphaColor(sgcUIThemeColors(utDark).Background));
  cbTheme.ItemIndex := CS_THEME_LIGHT;
  cbThemeChange(nil);
  DoPump(20);
  DoCheck('the light theme is back', calMonth.Theme = utLight);
  // keyboard edits, written to the event log
  vLines := memLog.Lines.Count;
  DoKey(sldPrice, vkRight);
  DoCheck('Right moves the low thumb of the range slider one step',
    SameValue(sldPrice.Value, 110) and SameValue(sldPrice.EndValue, 350));
  DoKey(rtgScore, vkRight);
  DoCheck('Right adds a star to the rating', SameValue(rtgScore.Value, 4));
  DoKey(spnQuantity, vkUp);
  DoCheck('Up adds one to the spin edit', SameValue(spnQuantity.Value, 4));
  DoCheck('the three edits are in the event log', memLog.Lines.Count >=
    vLines + 3);
  // read only
  chkReadOnly.IsChecked := True;
  vAll := True;
  for i := 0 to EditorCount - 1 do
    if not EditorAt(i).ReadOnly then
      vAll := False;
  DoCheck('the read-only switch reaches every editor', vAll);
  vLines := memLog.Lines.Count;
  DoKey(sldPrice, vkRight);
  DoKey(rtgScore, vkRight);
  DoKey(spnQuantity, vkUp);
  DoCheck('read only: the slider keeps its value',
    SameValue(sldPrice.Value, 110));
  DoCheck('read only: the rating keeps its value',
    SameValue(rtgScore.Value, 4));
  DoCheck('read only: the spin edit keeps its value',
    SameValue(spnQuantity.Value, 4));
  DoCheck('read only: no change is logged', memLog.Lines.Count = vLines);
  chkReadOnly.IsChecked := False;
  DoCheck('the read-only switch is off again', not spnQuantity.ReadOnly and
    not calMonth.ReadOnly);
  // a tap on a day of the calendar
  calMonth.GoToDate(EncodeDate(2026, 10, 1));
  vLines := memLog.Lines.Count;
  DoClickDate(EncodeDate(2026, 10, 21));
  DoCheck('a tap selects the day', Trunc(calMonth.Date) = Trunc(EncodeDate(2026,
    10, 21)));
  DoCheck('the selection is logged', memLog.Lines.Count > vLines);
  // token edit
  DoCheck('AddToken adds a chip', tokTags.AddToken('Android') and
    (tokTags.Tokens.IndexOf('Android') >= 0));
  DoCheck('the new chip is logged', Pos('OnTokenAdded: Android',
    memLog.Lines.Text) > 0);
  // colour picker
  clrAccent.SelectedColor := $FF1BAF7A;
  DoCheck('the colour picker keeps the selected colour',
    clrAccent.SelectedColor = $FF1BAF7A);
  // drop-down of the date picker
  dtpDate.DropDown;
  DoPump(60);
  DoCheck('DropDown opens the calendar of the date picker',
    dtpDate.DroppedDown);
  dtpDate.CloseUp(False);
  DoPump(60);
  DoCheck('CloseUp closes it', not dtpDate.DroppedDown);
  // export
  vFile := ChangeFileExt(FTestFile, '') + '_calendar.png';
  calMonth.SaveToPNG(vFile);
  DoCheck('SaveToPNG writes a PNG file', DoIsPNG(vFile));
  System.SysUtils.DeleteFile(vFile);
end;

{ ... truncated, see the full demo at Editors/Delphi/GalleryFMX/frmMain.pas }
```

