# TsgcFMXStepper - Example

Extracted from `frmMain.pas` in the **Wizard/FMX/Stepper** demo: the interface `uses` clause, the `TsgcFMXStepper` instance declarations and the routines that use them.

API reference: [TsgcFMXStepper](../reference/api/TsgcFMXStepper.md)
Source demo: `Wizard/FMX/Stepper` (file `frmMain.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types,
  FMX.Controls.Presentation, FMX.ListBox, FMX.Layouts, FMX.Memo,
  FMX.ScrollBox, FMX.Memo.Types, System.SysUtils, System.Classes,
  FMX.Graphics, FMX.Controls, FMX.Forms, FMX.Dialogs, FMX.StdCtrls,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcWizard_Model, sgcWizard_FMX;

    stpHorizontal: TsgcFMXStepper;
    stpVertical: TsgcFMXStepper;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  // hidden switch used by the build verification: /snapshot <file.png>
  // advances, marks an error and a skipped step, switches to the dark theme,
  // saves the window to a PNG file and exits
  if (ParamCount >= 2) and SameText(ParamStr(1), '/snapshot') then
  begin
    FSnapshotFile := ParamStr(2);
    tmrSnapshot.Enabled := True;
  end;
  DoLog('Stepper started with ' + IntToStr(stpHorizontal.Steps.Count) +
    ' steps');
end;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
begin
  stpHorizontal.Theme := aTheme;
  stpVertical.Theme := aTheme;
  sgcUIApplyThemeFMX(pnlTop, aTheme, False);
  sgcUIApplyThemeFMX(memoLog, aTheme, False);
end;

procedure TFormMain.DoSetActive(aIndex: Integer);
begin
  if (aIndex < 0) or (aIndex >= stpHorizontal.Steps.Count) then
    Exit;
  // with AutoStates the steps before aIndex become completed (unless they
  // are error or skipped) and the steps after it pending
  stpHorizontal.ActiveIndex := aIndex;
  stpVertical.ActiveIndex := aIndex;
end;

procedure TFormMain.DoSetState(aState: TsgcWizardStepState);
var
  i: Integer;
begin
  i := stpHorizontal.ActiveIndex;
  if i < 0 then
    Exit;
  stpHorizontal.Steps.Items[i].State := aState;
  stpVertical.Steps.Items[i].State := aState;
  DoLog('Step "' + stpHorizontal.Steps.Items[i].Caption + '" marked ' +
    CS_STATES[aState]);
end;

procedure TFormMain.btnBackClick(Sender: TObject);
begin
  DoSetActive(stpHorizontal.ActiveIndex - 1);
end;

procedure TFormMain.btnAdvanceClick(Sender: TObject);
begin
  DoSetActive(stpHorizontal.ActiveIndex + 1);
end;

procedure TFormMain.btnSkipClick(Sender: TObject);
begin
  // the skipped step keeps its state when the next step becomes active
  DoSetState(wssSkipped);
  DoSetActive(stpHorizontal.ActiveIndex + 1);
end;

procedure TFormMain.btnResetClick(Sender: TObject);
var
  i: Integer;
begin
  for i := 0 to stpHorizontal.Steps.Count - 1 do
  begin
    stpHorizontal.Steps.Items[i].State := wssPending;
    stpVertical.Steps.Items[i].State := wssPending;
  end;
  DoSetActive(0);
  // ActiveIndex may not have changed, so apply the automatic states now
  stpHorizontal.Model.ApplyAutoStates;
  stpVertical.Model.ApplyAutoStates;
  DoLog('Reset');
end;

procedure TFormMain.StepperStepClick(Sender: TObject; aIndex: Integer;
  var aAllow: Boolean);
begin
  // a completed step (or an error step before the active one) was clicked;
  // aAllow True makes it the active step of that stepper, keep both in sync
  DoLog('Step clicked: ' + TsgcFMXStepper(Sender).Steps.Items[aIndex].Caption);
  aAllow := False;
  DoSetActive(aIndex);
end;

procedure TFormMain.StepperActiveChange(Sender: TObject);
begin
  if Sender = stpHorizontal then
    DoLog('Active step: ' + stpHorizontal.Steps.Items
      [stpHorizontal.ActiveIndex].Caption);
end;

```

