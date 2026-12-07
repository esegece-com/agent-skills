# TsgcFMXDBButtonEdit - Example

Extracted from `frmMain.pas` in the **Editors/FMX/DataAware** demo: the interface `uses` clause, the `TsgcFMXDBButtonEdit` instance declarations and the routines that use them.

API reference: [TsgcFMXDBButtonEdit](../reference/api/TsgcFMXDBButtonEdit.md)
Source demo: `Editors/FMX/DataAware` (file `frmMain.pas`)

```pascal
uses
  System.Types, System.UITypes, FMX.Types, FMX.Dialogs,
  FMX.Controls.Presentation, FMX.Layouts, FMX.Memo, FMX.ScrollBox,
  FMX.Memo.Types, FMX.Grid.Style, System.Rtti, System.SysUtils,
  System.Variants, System.Classes, FMX.Graphics, FMX.Controls, FMX.Forms,
  FMX.StdCtrls, FMX.Edit, System.Math, Data.DB, FMX.Grid,
  FireDAC.Stan.Intf, FireDAC.Stan.Option, FireDAC.Stan.Param,
  FireDAC.Stan.Error, FireDAC.DatS, FireDAC.Phys.Intf, FireDAC.DApt.Intf,
  FireDAC.Comp.DataSet, FireDAC.Comp.Client,
{$IFDEF MSWINDOWS}Winapi.Windows, {$ENDIF}
{$IFDEF MSWINDOWS}Winapi.Messages, {$ENDIF}
  // sgc
  sgcEditors_Types, sgcEditors_Button, sgcEditors_FMX, sgcEditors_FMX_Date,
  sgcEditors_FMX_Value, sgcEditors_FMX_DB, sgcUICore_Validation_FMX;

    dbbVoucher: TsgcFMXDBButtonEdit;

procedure TFormMain.dbbVoucherButtonClick(Sender: TObject;
  aButton: TsgcEditorButton);
begin
  // the ellipsis button (or F2) picks the voucher of the season; the new
  // text puts the dataset in edit mode and Post writes it
  dbbVoucher.Text := 'AUTUMN26';
  DoLog('Voucher AUTUMN26 for booking ' + cdsBookings.FieldByName('ID')
    .AsString);
end;

function TFormMain.DoShowsText(const aPhone: string; aDeposit: Double;
  const aRoom, aRoomName, aVoucher, aNotes: string): Boolean;
begin
  // what the editors of the third column show
  Result := (dbmPhone.Text = aPhone) and
    (Abs(dbcDeposit.Value - aDeposit) < 0.001) and (dblRoom.KeyValue = aRoom)
    and (dblRoom.Text = aRoomName) and (dbbVoucher.Text = aVoucher) and
    (dbmNotes.Text = aNotes);
end;

procedure TFormMain.DoRunTextChecks;
begin
  DoCheck('the editors of the third column are bound to their fields',
    (dbmPhone.Field = DoField('PHONE')) and
    (dbcDeposit.Field = DoField('DEPOSIT')) and (dblRoom.Field = DoField('ROOM')
    ) and (dbbVoucher.Field = DoField('VOUCHER')) and
    (dbmNotes.Field = DoField('NOTES')));
  DoCheck('the room lookup lists the four rooms of the second dataset',
    (dblRoom.ListSource = dsRooms) and cdsRooms.Active and
    (cdsRooms.RecordCount = 4) and (dblRoom.LookupModel.Items.Count = 4));
  DoCheck('the grid hides the notes', not DoField('NOTES').Visible);
  DoCheck('the masked edit takes the EditMask of the field',
    (dbmPhone.EditMask = '') and dbmPhone.IsComplete);
  DoCheck('the editors of the third column show booking 1',
    DoShowsText('(555) 201-3344', 150, 'DBL', 'Double room', 'WELCOME10',
    'Late arrival, around 23:00.'));
  // booking 4: no phone, and the phone is required
  cdsBookings.Locate('ID', 4, []);
  DoPump(30);
  DoCheck('booking 4: the phone, deposit, room, voucher and notes are empty',
    dbmPhone.IsEmpty and dbcDeposit.IsEmpty and (dblRoom.KeyValue = '') and
    (dblRoom.Text = '') and (dbbVoucher.Text = '') and (dbmNotes.Text = ''));
  DoCheck('the phone field is required', DoField('PHONE').Required);
  btnValidate.OnClick(btnValidate);
  DoPump(30);
  DoCheck('Validate on booking 4 finds one error', (not valBooking.IsValid) and
    (valBooking.ErrorCount = 1));
  DoCheck('the validator shows "Phone is required." on the phone',
    valBooking.ErrorOf(dbmPhone) = 'Phone is required.');
  DoCheck('the status label and the log show the error',
    (lblValid.Text = 'Booking 4: Phone is required.') and
    (Pos('Booking 4: Phone is required.', memLog.Text) > 0));
  DoNavigate(nbFirst);
  DoCheck('another booking clears the errors and the status',
    (valBooking.ErrorCount = 0) and (lblValid.Text = CS_NOT_VALIDATED));
  btnValidate.OnClick(btnValidate);
  DoCheck('Validate on booking 1: valid', valBooking.IsValid and
    (lblValid.Text = 'Booking 1 is valid'));
  // edits through the editors
  DoFocus(dbmPhone);
  dbmPhone.Text := '(555) 999-0000';
  DoCheck('a new phone puts the dataset in edit mode',
    cdsBookings.State = dsEdit);
  DoKey(vkReturn);
  DoCheck('Enter writes the phone with its literals',
    DoField('PHONE').AsString = '(555) 999-0000');
  DoFocus(dbcDeposit);
  dbcDeposit.Value := 175;
  DoKey(vkReturn);
  DoCheck('Enter writes the deposit',
    Abs(DoField('DEPOSIT').AsCurrency - 175) < 0.001);
  DoFocus(dblRoom);
  dblRoom.KeyValue := 'STE';
  DoCheck('a new room key shows the name of the room', dblRoom.Text = 'Suite');
  DoKey(vkReturn);
  DoCheck('Enter writes the room key', DoField('ROOM').AsString = 'STE');
  DoFocus(dbmNotes);
  dbmNotes.Text := 'Late arrival, around 23:30.';
  DoFocus(edtGuest);
  DoCheck('leaving the memo writes the notes',
    DoField('NOTES').AsString = 'Late arrival, around 23:30.');
  DoNavigate(nbPost);
  DoCheck('Post stores the phone, deposit, room, voucher and notes',
    (cdsBookings.State = dsBrowse) and
    (DoField('PHONE').AsString = '(555) 999-0000') and
    (Abs(DoField('DEPOSIT').AsCurrency - 175) < 0.001) and
    (DoField('ROOM').AsString = 'STE') and
    (DoField('VOUCHER').AsString = 'AUTUMN26') and
    (DoField('NOTES').AsString = 'Late arrival, around 23:30.'));
  // away and back
  DoNavigate(nbNext);
  DoCheck('Next: the third column shows booking 2',
    DoShowsText('(555) 310-7788', 80, 'SGL', 'Single room', '',
    'Quiet room, please.'));
  DoNavigate(nbPrior);
  DoCheck('Prior: the third column shows the stored booking 1',
    DoShowsText('(555) 999-0000', 175, 'STE', 'Suite', 'AUTUMN26',
    'Late arrival, around 23:30.'));
  // Escape restores the phone
  DoFocus(dbmPhone);
  dbmPhone.Text := '(555) 000-1111';
  DoKey(vkEscape);
  DoCheck('Escape restores the phone', dbmPhone.Text = '(555) 999-0000');
  if cdsBookings.State = dsEdit then
    cdsBookings.Cancel;
  // an empty deposit writes null
  DoFocus(dbcDeposit);
  dbcDeposit.Clear;
  DoKey(vkReturn);
  DoCheck('an empty deposit writes null', DoField('DEPOSIT').IsNull);
  DoNavigate(nbCancel);
  DoCheck('Cancel brings the deposit back',
    (Abs(DoField('DEPOSIT').AsCurrency - 175) < 0.001) and
    (Abs(dbcDeposit.Value - 175) < 0.001));
  // check groups: the values in a string field, a bit mask in an integer
  DoCheck('the interests show the values of booking 1',
    (dbgInterests.Value = 'tours;spa') and (dbgInterests.CheckedCount = 2));
  DoCheck('the extras show the bit mask 5 of booking 1',
    dbgExtras.Checked[0] and not dbgExtras.Checked[1] and dbgExtras.Checked[2]);
  dbgExtras.Toggle(1);
  dbgInterests.Toggle(3);
  DoCheck('a toggle puts the dataset in edit mode', cdsBookings.State = dsEdit);
  DoNavigate(nbPost);
  DoCheck('Post stores the bit mask 7 and the values tours;spa;sports',
    (DoField('EXTRAS').AsInteger = 7) and
    (DoField('INTERESTS').AsString = 'tours;spa;sports'));
end;

```

