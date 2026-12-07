# TsgcFMXTimePicker - Example

Extracted from `frmMain.pas` in the **Editors/FMX/BookingForm** demo: the interface `uses` clause, the `TsgcFMXTimePicker` instance declarations and the routines that use them.

API reference: [TsgcFMXTimePicker](../reference/api/TsgcFMXTimePicker.md)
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

    tmpCheckIn: TsgcFMXTimePicker;
    tmpCheckOut: TsgcFMXTimePicker;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  // fixed values, so every run shows the same booking; "today" is
  // 2026-10-01, so a day before it cannot be the check-in
  calStay.MinDate := EncodeDate(2026, 10, 1);
  calStay.CalendarModel.Today := EncodeDate(2026, 10, 1);
  calStay.GoToDate(EncodeDate(2026, 10, 1));
  calStay.RangeStart := EncodeDate(2026, 10, 14);
  calStay.RangeEnd := EncodeDate(2026, 10, 18);
  // the hotel opens the rooms from 14:00 and wants them back by 12:00
  tmpCheckIn.MinTime := EncodeTime(14, 0, 0, 0);
  tmpCheckIn.MaxTime := EncodeTime(22, 0, 0, 0);
  tmpCheckIn.Time := EncodeTime(15, 0, 0, 0);
  tmpCheckOut.MinTime := EncodeTime(7, 0, 0, 0);
  tmpCheckOut.MaxTime := EncodeTime(12, 0, 0, 0);
  tmpCheckOut.Time := EncodeTime(11, 0, 0, 0);
  clrLabel.SelectedColor := $FF2A78D6;
  cboRoom.ItemIndex := 1;
  curDeposit.Value := 100;
  DoPickersFromStay;
  memPaste.Text := CS_SAMPLE_MAIL;
  chkAIProvider.IsChecked := True;
  FReady := True;
  DoSelectProvider;
  DoUpdateSummary;
  lblStatus.Text := 'Check the summary, then click Book';
  // hidden switches used by the build verification:
  // /snapshot <file.png> saves the window to a PNG file and exits;
  // /test [file.txt] (or --test, -test) fills the form, writes one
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
      FTestFile := ExtractFilePath(ParamStr(0)) + 'bookingform_test.txt';
    tmrTest.Enabled := True;
  end;
end;

function TFormMain.DoTimeText(aPicker: TsgcFMXTimePicker): string;
begin
  if aPicker.IsEmpty then
    Result := '(no time)'
  else
    Result := FormatDateTime('hh:nn', aPicker.Time);
end;

function TFormMain.DoValidate: string;
begin
  Result := '';
  if (calStay.RangeStart <= 0) or (calStay.RangeEnd < calStay.RangeStart) then
    Result := 'Choose the check-in and the check-out day'
  else if DoNights < 1 then
    Result := 'A stay needs at least one night'
  else if tmpCheckIn.IsEmpty or tmpCheckOut.IsEmpty then
    Result := 'Choose the check-in and the check-out time'
  else if spnGuests.IsEmpty then
    Result := 'Enter the number of guests';
end;

procedure TFormMain.DoUpdateSummary;
var
  vNights: Integer;
  vGuest: string;
begin
  if not FReady then
    Exit;
  vNights := DoNights;
  memSummary.Lines.BeginUpdate;
  try
    memSummary.Lines.Clear;
    if vNights > 0 then
    begin
      memSummary.Lines.Add('Check-in: ' + DoDateText(calStay.RangeStart) +
        ' at ' + DoTimeText(tmpCheckIn));
      memSummary.Lines.Add('Check-out: ' + DoDateText(calStay.RangeEnd) + ' at '
        + DoTimeText(tmpCheckOut));
      memSummary.Lines.Add('Nights: ' + IntToStr(vNights));
    end
    else
      memSummary.Lines.Add('Stay: click the check-out day');
    if spnGuests.IsEmpty then
      memSummary.Lines.Add('Guests: none')
    else
      memSummary.Lines.Add('Guests: ' + FormatFloat('0', spnGuests.Value));
    vGuest := edtGuestName.Text;
    if vGuest = '' then
      vGuest := '(no name)';
    vGuest := vGuest + ', ' + cboRoom.Items[cboRoom.ItemIndex];
    if chkNonSmoking.IsChecked then
      vGuest := vGuest + ', non-smoking';
    memSummary.Lines.Add('Guest: ' + vGuest);
    memSummary.Lines.Add('Hotel class: ' + FormatFloat('0', rtgClass.Value) +
      ' stars or more');
    memSummary.Lines.Add('Requests: ' + DoRequestsText);
    memSummary.Lines.Add('Label: ' + DoHexText);
    memSummary.Lines.Add('Contact: ' + mskPhone.Text + ', ' + lkpCountry.Text);
    memSummary.Lines.Add('Deposit: ' + FormatFloat('0.00', curDeposit.Value));
  finally
    memSummary.Lines.EndUpdate;
  end;
  // the stripe above the summary shows the label colour
  shpLabel.Fill.Color := clrLabel.SelectedColor;
end;

{ ... truncated, see the full demo at Editors/FMX/BookingForm/frmMain.pas }
```

