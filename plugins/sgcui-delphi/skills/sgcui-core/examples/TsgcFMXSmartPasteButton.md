# TsgcFMXSmartPasteButton - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/GalleryFMX** demo: the interface `uses` clause, the `TsgcFMXSmartPasteButton` instance declarations and the routines that use them.

API reference: [TsgcFMXSmartPasteButton](../reference/api/TsgcFMXSmartPasteButton.md)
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

    btnSmartPaste: TsgcFMXSmartPasteButton;

procedure TFormMain.DoRunSmartPasteChecks;
var
  oFields: TsgcUISmartPasteFields;
  oField: TsgcUISmartPasteField;
  i, vEnabled, vRoom: Integer;
  vName, vMail, vTokens: string;
  vArrival, vCheckIn: TDateTime;
  vGuests: Double;
  vSmoke: Boolean;
  vEnd: Cardinal;

  function DoSameTime(aTime, aExpected: TDateTime): Boolean;
  begin
    Result := Abs(Frac(aTime) - Frac(aExpected)) < 1 / 86400;
  end;

  function DoSameState: Boolean;
  begin
    // every control of the booking form holds the value it had before
    Result := (edtGuestName.Text = vName) and (edtEmail.Text = vMail) and
      (cboRoom.ItemIndex = vRoom) and (Trunc(dteArrival.Date) = Trunc(vArrival))
      and DoSameTime(tmpCheckIn.Time, vCheckIn) and
      SameValue(spnGuests.Value, vGuests) and
      (tokRequests.Tokens.CommaText = vTokens) and
      (chkNonSmoking.IsChecked = vSmoke);
  end;

begin
  // the fields: the explicit check box first, then the controls of the form
  oFields := TsgcUISmartPasteFields.Create(nil, TsgcFMXSmartPasteField);
  try
    SmartPaste.DiscoverFields(oFields);
    vEnabled := 0;
    for i := 0 to oFields.Count - 1 do
      if oFields[i].Enabled then
        Inc(vEnabled);
    DoCheck('Smart Paste finds the 8 fields of the booking form', vEnabled = 8);
    oField := oFields.Find('edtGuestName');
    DoCheck('a label (FocusControl) describes the guest name',
      (oField <> nil) and (oField.Description = 'Guest name'));
    oField := oFields.Find('NonSmoking');
    DoCheck('the explicit field describes the check box', (oField <> nil) and
      (oField.Description = 'Non-smoking room') and
      (oField.FieldType = uspfBoolean));
    oField := oFields.Find('cboRoom');
    DoCheck('the room types of the combo box are the allowed values',
      (oField <> nil) and (oField.FieldType = uspfChoice) and
      (oField.AllowedValues.Count = 4));
    oField := oFields.Find('dteArrival');
    DoCheck('the date edit is a date field', (oField <> nil) and
      (oField.FieldType = uspfDate));
    oField := oFields.Find('tmpCheckIn');
    DoCheck('the sgcEditors time picker is a time field', (oField <> nil) and
      (oField.FieldType = uspfTime) and (oField.Description = 'Check-in time'));
    DoCheck('the paste box and the event log are not fields',
      (oFields.Find('memPaste') = nil) and (oFields.Find('memLog') = nil));
  finally
    oFields.Free;
  end;
  DoCheck('the Smart Paste button is linked',
    btnSmartPaste.SmartPaste = SmartPaste);
  vName := edtGuestName.Text;
  vMail := edtEmail.Text;
  vRoom := cboRoom.ItemIndex;
  vArrival := dteArrival.Date;
  vCheckIn := tmpCheckIn.Time;
  vGuests := spnGuests.Value;
  vTokens := tokRequests.Tokens.CommaText;
  vSmoke := chkNonSmoking.IsChecked;

  // "Name: value" lines without a provider: the rule parser
  btnSampleLinesClick(nil);
  DoCheck('the lines sample runs without a provider',
    SmartPaste.Provider = nil);
  btnFillClick(nil);
  DoCheck('rules: the guest name and the e-mail',
    (edtGuestName.Text = 'Tom Fischer') and
    (edtEmail.Text = 'tom.fischer@example.com'));
  DoCheck('rules: the combo box picks the suite', cboRoom.ItemIndex = 3);
  DoCheck('rules: the date edit', Trunc(dteArrival.Date)
    = Trunc(EncodeDate(2026, 11, 3)));
  DoCheck('rules: the time picker', DoSameTime(tmpCheckIn.Time,
    EncodeTime(16, 30, 0, 0)));
  DoCheck('rules: the spin edit', SameValue(spnGuests.Value, 2));
  DoCheck('rules: the token edit', (tokRequests.Tokens.Count = 2) and
    (tokRequests.Tokens.IndexOf('Spa access') >= 0) and
    (tokRequests.Tokens.IndexOf('Late check-out') >= 0));
  DoCheck('rules: the check box', chkNonSmoking.IsChecked);
  DoCheck('rules: 8 values written and shown in the status',
    (SmartPaste.LastValues.Count = 8) and
    (Pos('filled 8 fields', lblPasteStatus.Text) > 0));
  DoCheck('rules: Undo is ready', SmartPaste.CanUndo);
  btnUndoClick(nil);
  DoCheck('Undo restores every control after the lines', DoSameState);

  // a free text e-mail: the canned AI provider answers it
  btnSampleMailClick(nil);
  DoCheck('the e-mail sample uses the canned AI provider',
    SmartPaste.Provider = CannedProvider);
  btnFillClick(nil);
  DoCheck('AI: the guest name and the e-mail',
    (edtGuestName.Text = 'Laura Bianchi') and
    (edtEmail.Text = 'laura.bianchi@example.com'));
  DoCheck('AI: the twin room', cboRoom.ItemIndex = 2);
  DoCheck('AI: the arrival date and the check-in time',
    (Trunc(dteArrival.Date) = Trunc(EncodeDate(2026, 10, 22))) and
    DoSameTime(tmpCheckIn.Time, EncodeTime(18, 0, 0, 0)));
  DoCheck('AI: three guests', SameValue(spnGuests.Value, 3));
  DoCheck('AI: the requests', (tokRequests.Tokens.Count = 3) and
    (tokRequests.Tokens.IndexOf('Parking') >= 0));
  DoCheck('AI: non-smoking', chkNonSmoking.IsChecked);
  btnUndoClick(nil);
  DoCheck('Undo restores every control after the e-mail', DoSameState);

  // in the background, the way the Smart Paste button pastes
  DoCheck('PasteAsync starts', SmartPaste.PasteAsync(CS_SAMPLE_MAIL));
  vEnd := TThread.GetTickCount + 10000;
  while SmartPaste.Busy and (TThread.GetTickCount < vEnd) do
    DoPump(20);
  DoCheck('the background paste fills the form', (not SmartPaste.Busy) and
    (edtGuestName.Text = 'Laura Bianchi') and SameValue(spnGuests.Value, 3));
  btnUndoClick(nil);
  DoCheck('Undo after the background paste', DoSameState);

  // a text without booking values fills nothing
  memPaste.Text := 'Hello, see you soon';
  btnFillClick(nil);
  DoCheck('a text without values fills nothing', DoSameState);
  DoCheck('LastError carries the provider error', Pos('canned AI provider',
    SmartPaste.LastError) > 0);
  DoCheck('the status shows why nothing was filled',
    Pos('Nothing filled', lblPasteStatus.Text) = 1);
end;

```

