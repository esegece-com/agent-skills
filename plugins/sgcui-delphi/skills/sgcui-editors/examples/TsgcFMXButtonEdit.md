# TsgcFMXButtonEdit - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/GalleryFMX** demo: the interface `uses` clause, the `TsgcFMXButtonEdit` instance declarations and the routines that use them.

API reference: [TsgcFMXButtonEdit](../reference/api/TsgcFMXButtonEdit.md)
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

    bedCoupon: TsgcFMXButtonEdit;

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

procedure TFormMain.bedCouponButtonClick(Sender: TObject;
  aButton: TsgcEditorButton);
begin
  DoLog('bedCoupon.OnButtonClick: ' + aButton.Hint);
  // the buttons also click while read only (a button may open a viewer),
  // so the handler leaves a read-only text alone
  if bedCoupon.ReadOnly then
    Exit;
  case aButton.Kind of
    ebkEllipsis:
      bedCoupon.Text := CS_COUPON;
    ebkClear:
      bedCoupon.Text := '';
  end;
end;

procedure TFormMain.DoRunNewEditorChecks;
var
  oStream: TMemoryStream;
  vText: string;
begin
  // button edit: the user buttons and the shortcut of the ellipsis
  bedCoupon.ButtonEditModel.ClickButton(bedCoupon.Buttons[1]);
  DoCheck('the ellipsis button picks the coupon', bedCoupon.Text = CS_COUPON);
  DoCheck('the button click is logged',
    Pos('bedCoupon.OnButtonClick: Pick the coupon', memLog.Lines.Text) > 0);
  bedCoupon.ButtonEditModel.ClickButton(bedCoupon.Buttons[2]);
  DoCheck('the clear button empties the edit', bedCoupon.Text = '');
  DoKey(bedCoupon, vkF2);
  DoCheck('F2, the shortcut of the ellipsis, picks the coupon',
    bedCoupon.Text = CS_COUPON);
  // search edit: Search fires OnSearch and keeps the text in the history
  sedFind.Text := 'Linux';
  sedFind.Search;
  DoCheck('Search fires OnSearch', Pos('sedFind.OnSearch: Linux',
    memLog.Lines.Text) > 0);
  DoCheck('the search goes to the history', (sedFind.History.Count = 4) and
    (sedFind.History.IndexOf('Linux') >= 0));
  // masked edit
  mskPhone.Text := '5551234567';
  DoCheck('the masked edit places the digits of a phone number',
    mskPhone.IsComplete and (mskPhone.EditText = '(555) 123-4567'));
  mskPhone.Text := '555';
  DoCheck('a short phone number is incomplete', not mskPhone.IsComplete);
  mskPhone.Clear;
  DoCheck('Clear empties the masked edit', mskPhone.IsEmpty);
  // currency edit
  DoCheck('the currency edit holds its amount',
    SameValue(curPrice.Value, 1250.5));
  curPrice.Value := 99.95;
  DoCheck('a new amount is logged', SameValue(curPrice.Value, 99.95) and
    (Pos('curPrice.OnChange', memLog.Lines.Text) > 0));
  // lookup edit
  DoCheck('the lookup shows the city of its key', (lkpCity.KeyValue = 'MAD') and
    (lkpCity.Text = 'Madrid'));
  lkpCity.KeyValue := 'BER';
  DoCheck('a new key selects Berlin', (lkpCity.Text = 'Berlin') and
    (lkpCity.ItemIndex = 1));
  DoCheck('the change is logged', Pos('lkpCity.OnChange: BER Berlin',
    memLog.Lines.Text) > 0);
  lkpCity.DropDown;
  DoPump(60);
  DoCheck('DropDown opens the list with its header row', lkpCity.DroppedDown and
    lkpCity.ShowHeader);
  lkpCity.CloseUp(False);
  DoPump(60);
  DoCheck('CloseUp closes it and keeps Berlin', not lkpCity.DroppedDown and
    (lkpCity.KeyValue = 'BER'));
  // memo
  mmoNotes.Text := 'Gift wrap, please.' + sLineBreak + 'Deliver after 5 pm.';
  DoCheck('the memo holds two lines', mmoNotes.Lines.Count = 2);
  DoCheck('the memo change is logged', Pos('mmoNotes.OnChange',
    memLog.Lines.Text) > 0);
  // export: the value text of the new editors is in the PNG
  oStream := TMemoryStream.Create;
  try
    lkpCity.SaveToPNG(oStream);
    DoCheck('SaveToPNG of the lookup writes a PNG', DoIsPNGStream(oStream));
    oStream.Clear;
    mmoNotes.SaveToPNG(oStream);
    DoCheck('SaveToPNG of the memo writes a PNG', DoIsPNGStream(oStream));
  finally
    oStream.Free;
  end;
  // check group: the Value in every ValueFormat, a toggle and the label
  DoCheck('the check group holds six items in two columns',
    (chkStatus.Items.Count = 6) and (chkStatus.Columns = 2));
  DoCheck('cgvfValues writes the values of Open and Review',
    chkStatus.Value = 'open;review');
  cbValueFormat.ItemIndex := Ord(cgvfStates);
  cbValueFormatChange(nil);
  DoCheck('cgvfStates writes one state per item', chkStatus.Value = '101000');
  cbValueFormat.ItemIndex := Ord(cgvfInteger);
  cbValueFormatChange(nil);
  DoCheck('cgvfInteger writes the bit mask', chkStatus.Value = '5');
  chkStatus.Toggle(1);
  DoCheck('Toggle checks SMS: the mask is 7 and the label follows',
    (chkStatus.Value = '7') and (lblCheckValue.Text = 'Value: 7'));
  DoCheck('the toggle is logged', Pos('chkStatus.OnChange: 7',
    memLog.Lines.Text) > 0);
  cbValueFormat.ItemIndex := Ord(cgvfValues);
  cbValueFormatChange(nil);
  // read only
  chkReadOnly.IsChecked := True;
  vText := chkStatus.Value;
  DoKey(chkStatus, vkSpace);
  DoCheck('read only: the check group keeps its value',
    chkStatus.Value = vText);
  bedCoupon.ButtonEditModel.ClickButton(bedCoupon.Buttons[2]);
  DoCheck('read only: the click is logged, the handler keeps the coupon',
    (bedCoupon.Text = CS_COUPON) and (Pos('OnButtonClick: Clear the coupon',
    memLog.Lines.Text) > 0));
  chkReadOnly.IsChecked := False;
end;

```

