# TsgcVCLBusyOverlay - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/Dialogs** demo: the interface `uses` clause, the `TsgcVCLBusyOverlay` instance declarations and the routines that use them.

API reference: [TsgcVCLBusyOverlay](../reference/api/TsgcVCLBusyOverlay.md)
Source demo: `Navigation/Delphi/Dialogs` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgc
  sgcUICore_Theme, sgcUICore_ISA101, sgcUICore_Lang, sgcNavigation_Dialog,
  sgcNavigation_Dialog_VCL, sgcNavigation_Busy, sgcNavigation_Busy_VCL;

    bsyPanel: TsgcVCLBusyOverlay;
    bsyForm: TsgcVCLBusyOverlay;

procedure TFormMain.btnBusyPanelClick(Sender: TObject);
begin
  if bsyPanel.Run(DoPanelWork, 'Copying the project files') then
    DoLog('Busy overlay on the panel: the worker finished.')
  else
    DoLog('Busy overlay on the panel: the worker was cancelled.');
end;

procedure TFormMain.bsyPanelCancel(Sender: TObject);
begin
  DoLog('OnCancel: the worker stops before the next file.');
end;

procedure TFormMain.btnBusyFormClick(Sender: TObject);
begin
  bsyForm.BeginBusy('Saving the settings');
  tmrFormBusy.Enabled := True;
  DoLog('Busy overlay on the form: BeginBusy.');
end;

procedure TFormMain.tmrFormBusyTimer(Sender: TObject);
begin
  tmrFormBusy.Enabled := False;
  bsyForm.EndBusy;
  DoLog('Busy overlay on the form: EndBusy.');
end;

```

