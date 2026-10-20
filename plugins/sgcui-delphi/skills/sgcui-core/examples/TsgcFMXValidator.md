# TsgcFMXValidator - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/ValidationFMX** demo: the interface `uses` clause, the `TsgcFMXValidator` instance declarations and the routines that use them.

API reference: [TsgcFMXValidator](../reference/api/TsgcFMXValidator.md)
Source demo: `Editors/Delphi/ValidationFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Layouts, FMX.ListBox, FMX.Memo,
{$IFDEF DXE8}
  FMX.ScrollBox,
{$ENDIF}
{$IFDEF DXE7}
  FMX.Controls.Presentation,
{$ENDIF}
  FMX.Edit, FMX.DateTimeCtrls,
  // sgc
  sgcUICore_Validation, sgcUICore_Validation_FMX, sgcEditors_Types,
  sgcEditors_Button, sgcEditors_FMX, sgcEditors_FMX_Button,
  sgcEditors_FMX_Mask, sgcEditors_FMX_Lookup, sgcEditors_FMX_Memo;

    valForm: TsgcFMXValidator;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  cboTrigger.Items.Add('Manual');
  cboTrigger.Items.Add('On exit');
  cboTrigger.Items.Add('On change');
  cboTrigger.ItemIndex := CS_TRIGGER_EXIT;
  cboDisplay.Items.Add('Border and icon');
  cboDisplay.Items.Add('Border');
  cboDisplay.Items.Add('Icon');
  cboDisplay.ItemIndex := CS_DISPLAY_BOTH;
  cboCountry.Items.Add('France');
  cboCountry.Items.Add('Germany');
  cboCountry.Items.Add('Italy');
  cboCountry.Items.Add('Netherlands');
  cboCountry.Items.Add('Spain');
  // fixed values, so every run shows the same form
  dteBirth.Date := EncodeDate(2026, 10, 13);
  memLog.Lines.Clear;
  DoLog('Ready: ' + IntToStr(valForm.Rules.Count) + ' rules');
  // hidden switch used by the build verification (Windows): /test
  // [file.txt] (or --test, -test) drives the form, writes one PASS / FAIL
  // line per check to the file and exits with the failure count
  if (ParamCount >= 1) and (SameText(ParamStr(1), '/test') or
    SameText(ParamStr(1), '--test') or SameText(ParamStr(1), '-test')) then
  begin
    if ParamCount >= 2 then
      FTestFile := ParamStr(2)
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'validationfmx_test.txt';
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.cboTriggerChange(Sender: TObject);
begin
  case cboTrigger.ItemIndex of
    CS_TRIGGER_MANUAL:
      valForm.Trigger := uvtManual;
    CS_TRIGGER_CHANGE:
      valForm.Trigger := uvtChange;
  else
    valForm.Trigger := uvtExit;
  end;
  DoLog('Trigger: ' + DoComboText(cboTrigger));
end;

procedure TFormMain.cboDisplayChange(Sender: TObject);
begin
  case cboDisplay.ItemIndex of
    CS_DISPLAY_BORDER:
      valForm.Display := [uvdBorder];
    CS_DISPLAY_ICON:
      valForm.Display := [uvdIcon];
  else
    valForm.Display := [uvdBorder, uvdIcon];
  end;
  DoLog('Display: ' + DoComboText(cboDisplay));
end;

procedure TFormMain.chkActiveChange(Sender: TObject);
begin
  // inactive: the errors are cleared and Validate always answers True
  valForm.Active := chkActive.IsChecked;
  if valForm.Active then
    DoLog('Validator active')
  else
    DoLog('Validator inactive');
end;

procedure TFormMain.btnValidateClick(Sender: TObject);
begin
  valForm.Validate;
end;

procedure TFormMain.btnClearErrorsClick(Sender: TObject);
begin
  valForm.ClearErrors;
  lblStatus.Text := 'Errors cleared';
end;

procedure TFormMain.btnFillValidClick(Sender: TObject);
begin
  edtName.Text := 'Laura Bianchi';
  edtEmail.Text := 'laura.bianchi@example.com';
  mskPhone.Text := '5551234567';
  bedUser.Text := 'lbianchi';
  edtPassword.Text := 'autumn2026';
  edtConfirm.Text := 'autumn2026';
  cboCountry.ItemIndex := cboCountry.Items.IndexOf('Italy');
  dteBirth.Date := EncodeDate(1990, 4, 12);
  lkpPlan.KeyValue := 'PRO';
  curBudget.Value := 120;
  memAbout.Text := 'Delphi developer in Milan.';
  swNewsletter.IsChecked := True;
  chkTerms.IsChecked := True;
  valForm.Validate;
end;

procedure TFormMain.bedUserButtonClick(Sender: TObject;
  aButton: TsgcEditorButton);
begin
  // stands for a request to your server: the answer arrives after the
  // local rules passed, and SetError shows it until the next check
  if not valForm.ValidateControl(bedUser) then
    Exit;
  if Pos(',' + LowerCase(bedUser.Text) + ',', CS_TAKEN_NAMES) > 0 then
  begin
    valForm.SetError(bedUser, CS_TAKEN_MESSAGE);
    lblStatus.Text := 'The server answered: the user name is taken';
  end
  else
    lblStatus.Text := 'The server answered: the user name is free';
end;

procedure TFormMain.valFormValidateRule(Sender: TObject;
  aRule: TsgcUIValidationRule; aControl: TComponent; const aValue: string;
  var aValid: Boolean; var aMessage: string);
begin
  // the custom rules (uvrCustom); aMessage = '' takes the ErrorMessage
  if aControl = bedUser then
    aValid := not DoIsReserved(aValue)
  else if aControl = swNewsletter then
    aValid := (aValue <> 'true') or (Trim(edtEmail.Text) <> '');
end;

procedure TFormMain.valFormErrorChange(Sender: TObject; aControl: TComponent;
  const aMessage: string);
begin
  if aMessage = '' then
    DoLog(aControl.Name + ': valid')
  else
    DoLog(aControl.Name + ': ' + aMessage);
end;

procedure TFormMain.valFormValidated(Sender: TObject; aValid: Boolean);
begin
  if aValid then
    lblStatus.Text := 'The form is valid'
  else
    lblStatus.Text := Format('%d fields need a correction',
      [valForm.ErrorCount]);
end;

function TFormMain.DoCountStandardErrors: Integer;
var
  i: Integer;
begin
  // the controls that are not sgcEditors get a frame
  Result := 0;
  for i := 0 to valForm.Errors.Count - 1 do
    if not(valForm.Errors.Objects[i] is TsgcFMXCustomEditor) then
      Inc(Result);
end;

procedure TFormMain.DoCheckRule(const aName: string; aControl: TControl;
  const aExpected: string);
var
  vValid: Boolean;
begin
  // aExpected = '' : the control is valid; else a part of its message
  vValid := valForm.ValidateControl(aControl);
  if aExpected = '' then
    DoCheck(aName, vValid and (valForm.ErrorOf(aControl) = ''))
  else
    DoCheck(aName, not vValid and (Pos(aExpected,
      valForm.ErrorOf(aControl)) > 0));
end;

{ ... truncated, see the full demo at Editors/Delphi/ValidationFMX/frmMain.pas }
```

