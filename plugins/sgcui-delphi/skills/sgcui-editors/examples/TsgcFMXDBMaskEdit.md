# TsgcFMXDBMaskEdit - Example

Extracted from `frmMain.pas` in the **Editors/FMX/DataAware** demo: the interface `uses` clause, the `TsgcFMXDBMaskEdit` instance declarations and the routines that use them.

API reference: [TsgcFMXDBMaskEdit](../reference/api/TsgcFMXDBMaskEdit.md)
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

    edtGuest: TsgcFMXDBMaskEdit;
    dbmPhone: TsgcFMXDBMaskEdit;

procedure TFormMain.valBookingGetValue(Sender: TObject; aControl: TComponent;
  var aValue: string; var aHandled: Boolean);
begin
  // the validator reads the standard controls and the Smart Paste controls
  // itself; the value of a data-aware editor comes from this event
  if aControl = dbmPhone then
  begin
    aValue := dbmPhone.Text;
    aHandled := True;
  end;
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

procedure TFormMain.DoRunChecks;
begin
  DoCheck('the dataset is open with six bookings', cdsBookings.Active and
    (cdsBookings.RecordCount = 6));
  DoCheck('the data source is on the bookings',
    dsBookings.DataSet = cdsBookings);
  DoCheck('the editors are bound to their fields',
    (dbsNights.Field = DoField('NIGHTS')) and
    (dbdArrival.Field = DoField('ARRIVAL')) and
    (dbtArrival.Field = DoField('ARRIVAL')) and
    (dbrScore.Field = DoField('SCORE')) and
    (dbsBudget.Field = DoField('BUDGETMIN')) and
    (dbsBudget.EndField = DoField('BUDGETMAX')));
  // navigation: the editors follow the current record
  DoCheck('the editors show booking 1', DoShows(4, 4.5, '2026-10-14',
    EncodeTime(15, 30, 0, 0), 100, 250));
  DoNavigate(nbNext);
  DoCheck('Next on the navigator: the editors show booking 2',
    (DoField('ID').AsInteger = 2) and DoShows(2, 3, '2026-10-16',
    EncodeTime(18, 0, 0, 0), 80, 150));
  DoCheck('the record label follows', lblRecord.Text = 'Booking 2 of 6');
  DoNavigate(nbLast);
  DoCheck('Last on the navigator: the editors show booking 6',
    (DoField('ID').AsInteger = 6) and DoShows(1, 2.5, '2026-11-10',
    EncodeTime(16, 45, 0, 0), 60, 90));
  cdsBookings.Locate('ID', 4, []);
  DoPump(30);
  DoCheck('booking 4 has no details: the pickers and the spin edit are empty',
    dbsNights.IsEmpty and dbdArrival.IsEmpty and dbtArrival.IsEmpty and
    (dbsNights.InnerEdit.Text = '') and (dbdArrival.InnerEdit.Text = '') and
    (dbtArrival.InnerEdit.Text = ''));
  DoCheck('booking 4: no star, the budget thumbs at the ends',
    SameValue(dbrScore.Value, 0) and SameValue(dbsBudget.Value, 0) and
    SameValue(dbsBudget.EndValue, 500));
  DoNavigate(nbFirst);
  DoCheck('First on the navigator: back to booking 1',
    (DoField('ID').AsInteger = 1) and DoShows(4, 4.5, '2026-10-14',
    EncodeTime(15, 30, 0, 0), 100, 250));
  // edits through the editors
  DoFocus(dbsNights);
  DoKey(vkUp);
  DoCheck('Up on the nights puts the dataset in edit mode',
    cdsBookings.State = dsEdit);
  DoCheck('the state label follows', lblState.Text = 'State: edit');
  DoKey(vkReturn);
  DoCheck('Enter writes 5 nights to the field',
    DoField('NIGHTS').AsInteger = 5);
  DoFocus(dbrScore);
  DoKey(vkRight);
  DoCheck('Right adds half a star', SameValue(dbrScore.Value, 5));
  DoFocus(dbdArrival);
  dbdArrival.InnerEdit.Text := '2026-10-15';
  DoKey(vkReturn);
  DoCheck('the date picker writes the date and keeps the time',
    FormatDateTime('yyyy-mm-dd hh:nn', DoField('ARRIVAL').AsDateTime)
    = '2026-10-15 15:30');
  DoFocus(dbtArrival);
  dbtArrival.InnerEdit.Text := FormatDateTime('hh:nn',
    EncodeTime(17, 45, 0, 0));
  DoKey(vkReturn);
  DoCheck('the time picker writes the time and keeps the date',
    FormatDateTime('yyyy-mm-dd hh:nn', DoField('ARRIVAL').AsDateTime)
    = '2026-10-15 17:45');
  DoFocus(dbsBudget);
  DoKey(vkRight);
  DoCheck('Right moves the low budget thumb to 110',
    SameValue(dbsBudget.Value, 110));
  DoNavigate(nbPost);
  DoCheck('Post on the navigator stores the booking',
    cdsBookings.State = dsBrowse);
  DoCheck('the record holds every edit', (DoField('NIGHTS').AsInteger = 5) and
    SameValue(DoField('SCORE').AsFloat, 5) and
    (FormatDateTime('yyyy-mm-dd hh:nn', DoField('ARRIVAL').AsDateTime)
    = '2026-10-15 17:45') and SameValue(DoField('BUDGETMIN').AsFloat, 110) and
    SameValue(DoField('BUDGETMAX').AsFloat, 250));
  DoCheck('the post is logged', Pos('Posted booking 1', memLog.Text) > 0);
  // the focus loss writes the typed text, Cancel drops it
  DoFocus(dbsNights);
  dbsNights.InnerEdit.Text := '6';
  DoFocus(edtGuest);
  DoCheck('leaving the spin edit writes the typed nights',
    DoField('NIGHTS').AsInteger = 6);
  DoNavigate(nbCancel);
  DoCheck('Cancel on the navigator: the field and the editor return to 5',
    (DoField('NIGHTS').AsInteger = 5) and SameValue(dbsNights.Value, 5));
  // Escape restores the value of the field
  DoFocus(dbsNights);
  dbsNights.InnerEdit.Text := '9';
  DoKey(vkEscape);
  DoCheck('Escape restores the value of the field',
    dbsNights.InnerEdit.Text = '5');
  if cdsBookings.State = dsEdit then
    cdsBookings.Cancel;
  // the end thumb writes the second field
  dbsBudget.EndValue := 300;
  DoNavigate(nbPost);
  DoCheck('the end thumb writes BUDGETMAX',
    SameValue(DoField('BUDGETMAX').AsFloat, 300) and
    SameValue(DoField('BUDGETMIN').AsFloat, 110));
  // away and back: the editors show the stored record
  DoNavigate(nbNext);
  DoCheck('Next: the editors show booking 2 again', DoShows(2, 3, '2026-10-16',
    EncodeTime(18, 0, 0, 0), 80, 150));
  DoNavigate(nbPrior);
  DoCheck('Prior: the editors show the stored booking 1',
    DoShows(5, 5, '2026-10-15', EncodeTime(17, 45, 0, 0), 110, 300));
  // an empty text writes null
  DoFocus(dbsNights);
  dbsNights.InnerEdit.Text := '';
  DoKey(vkReturn);
  DoCheck('an empty spin edit writes null', DoField('NIGHTS').IsNull);
  DoNavigate(nbCancel);
  DoCheck('Cancel brings the nights back', DoField('NIGHTS').AsInteger = 5);
  DoRunTextChecks;
end;

{ ... truncated, see the full demo at Editors/FMX/DataAware/frmMain.pas }
```

