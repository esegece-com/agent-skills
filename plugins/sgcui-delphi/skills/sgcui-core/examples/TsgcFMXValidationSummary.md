# TsgcFMXValidationSummary - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/ValidationFMX** demo: the interface `uses` clause, the `TsgcFMXValidationSummary` instance declarations and the routines that use them.

API reference: [TsgcFMXValidationSummary](../reference/api/TsgcFMXValidationSummary.md)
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

    sumErrors: TsgcFMXValidationSummary;

procedure TFormMain.sumErrorsItemClick(Sender: TObject; aControl: TComponent);
begin
  DoLog('Summary: ' + aControl.Name + ' focused');
end;

procedure TFormMain.DoRunChecks;
var
  vErrors: Integer;
begin
  DoCheck('the validator holds the 19 rules of the form',
    valForm.Rules.Count = 19);
  DoCheck('the validator starts active, on exit, with border and icon',
    valForm.Active and (valForm.Trigger = uvtExit) and
    (valForm.Display = [uvdBorder, uvdIcon]));
  DoCheck('the summary hides itself while there is no error',
    not sumErrors.Visible);
  // the empty form
  DoCheck('Validate on the empty form answers False', not valForm.Validate);
  DoPump(60);
  vErrors := valForm.ErrorCount;
  DoCheck('ten fields of the empty form are invalid', vErrors = 10);
  DoCheck('Errors starts with the full name, in tab order',
    (valForm.Errors.Count = vErrors) and (valForm.Errors.Objects[0] = edtName)
    and (valForm.Errors[0] = 'Full name: Full name is required.'));
  DoCheck('the label of each control is the description in its message',
    (valForm.ErrorOf(cboCountry) = 'Country is required.') and
    (valForm.ErrorOf(lkpPlan) = 'Plan is required.'));
  DoCheck('the compare rule with a value refuses the unchecked terms',
    valForm.ErrorOf(chkTerms) = 'Accept the terms to continue.');
  DoCheck('the date range refuses a birth date under 18 years',
    Pos('18 or older', valForm.ErrorOf(dteBirth)) > 0);
  DoCheck('the number range refuses a budget of 0',
    valForm.ErrorOf(curBudget) <> '');
  DoCheck('the empty optional fields are valid',
    (valForm.ErrorOf(memAbout) = '') and (valForm.ErrorOf(edtConfirm) = '')
    and (valForm.ErrorOf(swNewsletter) = ''));
  DoCheck('the first invalid control gets the focus', DoHasFocus(edtName));
  DoCheck('the summary shows the errors', sumErrors.Visible);
  DoCheck('the status label shows the count', lblStatus.Text =
    '10 fields need a correction');
  DoCheck('OnErrorChange writes the errors to the log',
    Pos('edtEmail: E-mail is required.', memLog.Lines.Text) > 0);
  // display: border and icon, then each one alone
  DoCheck('every invalid control gets an icon',
    DoCountAdorners(TsgcFMXValidationIcon) = vErrors);
  DoCheck('the standard controls get a frame, the sgcEditors draw their own',
    DoCountAdorners(TsgcFMXValidationFrame) = DoCountStandardErrors);
  cboDisplay.ItemIndex := CS_DISPLAY_ICON;
  valForm.Validate;
  DoPump(30);
  DoCheck('Display Icon: icons and no frame',
    (DoCountAdorners(TsgcFMXValidationIcon) = vErrors) and
    (DoCountAdorners(TsgcFMXValidationFrame) = 0));
  cboDisplay.ItemIndex := CS_DISPLAY_BORDER;
  valForm.Validate;
  DoPump(30);
  DoCheck('Display Border: frames and no icon',
    (DoCountAdorners(TsgcFMXValidationIcon) = 0) and
    (DoCountAdorners(TsgcFMXValidationFrame) = DoCountStandardErrors));
  cboDisplay.ItemIndex := CS_DISPLAY_BOTH;
  DoCheck('the display switch is back to border and icon',
    valForm.Display = [uvdBorder, uvdIcon]);
  // ClearErrors
  btnClearErrorsClick(nil);
  DoPump(30);
  DoCheck('ClearErrors removes every error and adorner',
    (valForm.ErrorCount = 0) and (DoCountAdorners(TsgcFMXValidationIcon) = 0)
    and (DoCountAdorners(TsgcFMXValidationFrame) = 0));
  // Active
  chkActive.IsChecked := False;
  DoCheck('the Active switch turns the validator off', not valForm.Active);
  DoCheck('inactive: Validate answers True and shows nothing',
    valForm.Validate and (valForm.ErrorCount = 0));
  chkActive.IsChecked := True;
  DoCheck('active again: the empty form is invalid', not valForm.Validate);
  valForm.ClearErrors;
end;

{ ... truncated, see the full demo at Editors/Delphi/ValidationFMX/frmMain.pas }
```

