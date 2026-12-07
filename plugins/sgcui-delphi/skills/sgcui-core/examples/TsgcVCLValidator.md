# TsgcVCLValidator - Example

Extracted from `uEditorValidation.pas` in the **Editors/Delphi/00.QuickStart/04.EditorValidation** demo: the interface `uses` clause, the `TsgcVCLValidator` instance declarations and the routines that use them.

API reference: [TsgcVCLValidator](../reference/api/TsgcVCLValidator.md)
Source demo: `Editors/Delphi/00.QuickStart/04.EditorValidation` (file `uEditorValidation.pas`)

```pascal
uses
  SysUtils, Classes, Controls, Forms, StdCtrls, Dialogs,
  // sgc
  sgcUICore_Validation, sgcUICore_Validation_VCL, sgcEditors_VCL,
  sgcEditors_VCL_Value, sgcEditors_VCL_Mask, sgcEditors_VCL_Lookup;

    Validator: TsgcVCLValidator;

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
    lblStatus.Caption := 'The form is valid.'
  else
    lblStatus.Caption := Format('%d fields need your attention.',
      [Validator.ErrorCount]);
end;

```

