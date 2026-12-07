# TsgcFMXValidator - Example

Extracted from `uEditorValidation.pas` in the **Editors/FMX/00.QuickStart/04.EditorValidation** demo: the interface `uses` clause, the `TsgcFMXValidator` instance declarations and the routines that use them.

API reference: [TsgcFMXValidator](../reference/api/TsgcFMXValidator.md)
Source demo: `Editors/FMX/00.QuickStart/04.EditorValidation` (file `uEditorValidation.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Controls.Presentation, FMX.Edit, System.SysUtils, System.Classes,
  FMX.Controls, FMX.Forms, FMX.StdCtrls, FMX.Dialogs,
  // sgc
  sgcUICore_Validation, sgcUICore_Validation_FMX, sgcEditors_FMX,
  sgcEditors_FMX_Value, sgcEditors_FMX_Mask, sgcEditors_FMX_Lookup;

    Validator: TsgcFMXValidator;

procedure TfrmEditorValidation.FormShow(Sender: TObject);
begin
  { a name that is too short, an e-mail without a domain and too many
    seats; the phone and the country stay empty }
  edtName.Text := 'Jo';
  edtEmail.Text := 'jo@';
  spnSeats.Value := 12;
  Validator.Validate;
end;

procedure TfrmEditorValidation.btnSendClick(Sender: TObject);
begin
  { Validate checks every rule; the errors are painted on the fields, listed
    in the summary, and the first invalid field gets the focus }
  if Validator.Validate then
    ShowMessage('Thank you, ' + edtName.Text + '. Your seats are booked.');
end;

procedure TfrmEditorValidation.btnClearClick(Sender: TObject);
begin
  Validator.ClearErrors;
end;

procedure TfrmEditorValidation.ValidatorValidated(Sender: TObject;
  aValid: Boolean);
begin
  { OnValidated runs after every Validate }
  if aValid then
    lblStatus.Text := 'The form is valid.'
  else
    lblStatus.Text := Format('%d fields need your attention.',
      [Validator.ErrorCount]);
end;

```

