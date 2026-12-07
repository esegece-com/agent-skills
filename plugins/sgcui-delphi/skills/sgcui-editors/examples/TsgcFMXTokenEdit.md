# TsgcFMXTokenEdit - Example

Extracted from `frmMain.pas` in the **Editors/FMX/BookingForm** demo: the interface `uses` clause, the `TsgcFMXTokenEdit` instance declarations and the routines that use them.

API reference: [TsgcFMXTokenEdit](../reference/api/TsgcFMXTokenEdit.md)
Source demo: `Editors/FMX/BookingForm` (file `frmMain.pas`)

```pascal
uses
  System.Types, System.Variants, FMX.Types, FMX.Dialogs,
  FMX.Controls.Presentation, FMX.ListBox, FMX.DateTimeCtrls, FMX.Edit,
  FMX.Layouts, FMX.Memo, FMX.ScrollBox, FMX.Memo.Types, FMX.Objects,
  System.UITypes, System.SysUtils, System.Classes, FMX.Graphics,
  FMX.Controls, FMX.Forms, FMX.StdCtrls, System.Math,
{$IFDEF MSWINDOWS}Winapi.Windows, {$ENDIF}
{$IFDEF MSWINDOWS}Winapi.Messages, {$ENDIF}
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcEditors_Types, sgcEditors_FMX,
  sgcEditors_FMX_Date, sgcEditors_FMX_Value, sgcEditors_FMX_Color,
  sgcEditors_FMX_Token, sgcUICore_AI, sgcUICore_AI_SmartPaste,
  sgcUICore_SmartPaste_FMX, sgcEditors_FMX_Mask, sgcEditors_FMX_Lookup,
  sgcEditors_FMX_Memo, sgcUICore_Validation_FMX;

    tokRequests: TsgcFMXTokenEdit;

function TFormMain.DoRequestsText: string;
var
  i: Integer;
begin
  Result := '';
  for i := 0 to tokRequests.Tokens.Count - 1 do
  begin
    if Result <> '' then
      Result := Result + ', ';
    Result := Result + tokRequests.Tokens[i];
  end;
  if Result = '' then
    Result := 'none';
end;

procedure TFormMain.tokRequestsTokenChange(Sender: TObject; aIndex: Integer;
  const aText: string);
begin
  DoUpdateSummary;
end;

procedure TFormMain.DoRunChecks;
var
  vCount: Integer;
  vColor: TsgcUIColor;
begin
  DoCheck('the form holds the eleven editors', EditorCount = 11);
  DoCheck('the summary shows the fixed stay of 4 nights',
    Pos('Nights: 4', memSummary.Text) > 0);
  // the stay by mouse: the check-in day, then the check-out day
  calStay.GoToDate(EncodeDate(2026, 10, 1));
  DoPump(60);
  DoCheck('the calendar shows 20 October 2026',
    DoClickDate(EncodeDate(2026, 10, 20)));
  DoClickDate(EncodeDate(2026, 10, 23));
  DoCheck('two clicks select the stay from 2026-10-20 to 2026-10-23',
    (Trunc(calStay.RangeStart) = Trunc(EncodeDate(2026, 10, 20))) and
    (Trunc(calStay.RangeEnd) = Trunc(EncodeDate(2026, 10, 23))));
  DoCheck('the summary follows the stay: 3 nights',
    Pos('Nights: 3', memSummary.Text) > 0);
  DoCheck('a day before today cannot be the check-in',
    not calStay.IsDateEnabled(EncodeDate(2026, 9, 30)));
  // the time pickers: Up steps the hour under the caret
  DoFocus(tmpCheckIn);
  tmpCheckIn.InnerEdit.SelStart := 0;
  DoKey(vkUp);
  DoCheck('Up on the hour moves the check-in to 16:00',
    DoSameTime(tmpCheckIn.Time, EncodeTime(16, 0, 0, 0)));
  DoCheck('the summary shows the new check-in time',
    Pos('at ' + FormatDateTime('hh:nn', EncodeTime(16, 0, 0, 0)),
    memSummary.Text) > 0);
  DoFocus(tmpCheckOut);
  tmpCheckOut.InnerEdit.Text := FormatDateTime('hh:nn',
    EncodeTime(13, 30, 0, 0));
  DoKey(vkReturn);
  DoCheck('a check-out after 12:00 is not accepted', Frac(tmpCheckOut.Time) <=
    EncodeTime(12, 0, 0, 0) + 1 / 86400);
  // the guests
  DoFocus(spnGuests);
  DoKey(vkUp);
  DoCheck('Up adds a guest', SameValue(spnGuests.Value, 3));
  DoCheck('the summary shows 3 guests', Pos('Guests: 3', memSummary.Text) > 0);
  spnGuests.Value := 8;
  DoKey(vkUp);
  DoCheck('the guests stop at 8', SameValue(spnGuests.Value, 8));
  spnGuests.Value := 2;
  // the requests: auto-complete, then a delimiter
  DoFocus(tokRequests);
  vCount := tokRequests.Tokens.Count;
  DoType('Par');
  DoCheck('typing opens the auto-complete list', tokRequests.DroppedDown);
  DoKey(vkDown);
  DoKey(vkReturn);
  DoCheck('Down and Enter pick Parking from the list',
    (tokRequests.Tokens.Count = vCount + 1) and
    (tokRequests.Tokens.IndexOf('Parking') >= 0));
  DoCheck('the list closes after the pick', not tokRequests.DroppedDown);
  DoType('Sea view,');
  DoCheck('a comma turns the typed text into a chip',
    tokRequests.Tokens.IndexOf('Sea view') >= 0);
  DoCheck('a request is added once', not tokRequests.AddToken('Breakfast'));
  DoCheck('the summary lists the requests', Pos('Breakfast, Parking, Sea view',
    memSummary.Text) > 0);
  // the hotel class
  DoFocus(rtgClass);
  DoKey(vkRight);
  DoCheck('Right adds a star to the hotel class', SameValue(rtgClass.Value, 5));
  DoCheck('the summary shows 5 stars', Pos('5 stars', memSummary.Text) > 0);
  // the label colour: the arrows move over the swatches, Enter picks
  vColor := clrLabel.SelectedColor;
  DoFocus(clrLabel);
  DoKey(vkRight);
  DoKey(vkReturn);
  DoCheck('Right and Enter pick another swatch', clrLabel.SelectedColor
    <> vColor);
  DoCheck('the stripe takes the label colour',
    shpLabel.Fill.Color = clrLabel.SelectedColor);
  DoCheck('the summary shows the label colour', Pos('Label: ' + DoHexText,
    memSummary.Text) > 0);
  // the validator: Book refuses invalid guest fields, focuses the first
  // one and lists every error in the summary
  edtGuestName.Text := '';
  edtEmail.Text := 'laura@';
  mskPhone.Clear;
  lkpCountry.KeyValue := '';
  vCount := memBookings.Lines.Count;
  btnBook.OnClick(btnBook);
  DoPump(60);
  DoCheck('Book refuses a form with invalid fields',
    (memBookings.Lines.Count = vCount) and not Validator.IsValid);
  DoCheck('four fields are invalid', Validator.ErrorCount = 4);
  DoCheck('the guest name is required',
    Pos('required', Validator.ErrorOf(edtGuestName)) > 0);
  DoCheck('the e-mail rule flags the address',
    Validator.ErrorOf(edtEmail) <> '');
  DoCheck('the phone and the country are required',
    (Validator.ErrorOf(mskPhone) <> '') and
    (Validator.ErrorOf(lkpCountry) <> ''));
  DoCheck('the first invalid field has the focus',
    ActiveControl = edtGuestName);
  DoCheck('the summary lists the errors', vsmErrors.Visible and
    (Validator.Errors.Count = 4));
  DoCheck('the status counts the errors', Pos('4 fields need attention',
    lblStatus.Text) = 1);
  curDeposit.Value := 20;
  DoCheck('a deposit under 50 is out of range',
    not Validator.ValidateControl(curDeposit));
  curDeposit.Value := 250;
  DoCheck('a deposit of 250 is in range',
    Validator.ValidateControl(curDeposit));
  edtGuestName.Text := 'R2D2';
  DoCheck('digits break the pattern of the name',
    not Validator.ValidateControl(edtGuestName));
  edtGuestName.Text := 'Al';
  DoCheck('a name of two letters is too short',
    not Validator.ValidateControl(edtGuestName));
  DoFocus(mskPhone);
  DoType('55512');
  DoCheck('an incomplete phone number is invalid',
    (not Validator.ValidateControl(mskPhone)) and
    (Pos('incomplete', Validator.ErrorOf(mskPhone)) > 0));
  edtGuestName.Text := 'Ana Lopez';
  edtEmail.Text := 'ana.lopez@example.com';
  mskPhone.Text := '(555) 123-4567';
  lkpCountry.KeyValue := 'ES';
  DoCheck('the guest fields are valid now', Validator.Validate and
    (Validator.ErrorCount = 0));
  DoCheck('the summary hides itself without errors', not vsmErrors.Visible);
  DoCheck('the summary shows the contact', Pos('Contact: (555) 123-4567, Spain',
    memSummary.Text) > 0);
  // book
  vCount := memBookings.Lines.Count;
  btnBook.OnClick(btnBook);
  DoCheck('Book adds the booking', memBookings.Lines.Count = vCount + 1);
  DoCheck('the booking holds the stay and the guests',
    (memBookings.Lines.Count > 0) and
    (Pos('2026-10-20 to 2026-10-23, 3 nights, 2 guests',
    memBookings.Lines[memBookings.Lines.Count - 1]) > 0));
  DoCheck('the status confirms the booking', Pos('Booked', lblStatus.Text) = 1);
  // a stay without a night is refused
  calStay.RangeStart := EncodeDate(2026, 10, 20);
  calStay.RangeEnd := EncodeDate(2026, 10, 20);
  btnBook.OnClick(btnBook);
  DoCheck('a stay without a night is refused',
    (memBookings.Lines.Count = vCount + 1) and
    (Pos('at least one night', lblStatus.Text) > 0));
  DoRunSmartPasteChecks;
end;

{ ... truncated, see the full demo at Editors/FMX/BookingForm/frmMain.pas }
```

