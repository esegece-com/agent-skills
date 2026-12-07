# TsgcVCLTaskDialog - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/Dialogs** demo: the interface `uses` clause, the `TsgcVCLTaskDialog` instance declarations and the routines that use them.

API reference: [TsgcVCLTaskDialog](../reference/api/TsgcVCLTaskDialog.md)
Source demo: `Navigation/Delphi/Dialogs` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgc
  sgcUICore_Theme, sgcUICore_ISA101, sgcUICore_Lang, sgcNavigation_Dialog,
  sgcNavigation_Dialog_VCL, sgcNavigation_Busy, sgcNavigation_Busy_VCL;

    tdlMain: TsgcVCLTaskDialog;
    tdlProgress: TsgcVCLTaskDialog;

function TFormMain.DoResultName(aModalResult: Integer): string;
var
  i: Integer;
begin
  case aModalResult of
    mrNone:
      Result := 'mrNone';
    mrOk:
      Result := 'mrOk';
    mrCancel:
      Result := 'mrCancel';
    mrAbort:
      Result := 'mrAbort';
    mrRetry:
      Result := 'mrRetry';
    mrIgnore:
      Result := 'mrIgnore';
    mrYes:
      Result := 'mrYes';
    mrNo:
      Result := 'mrNo';
  else
    Result := IntToStr(aModalResult);
  end;
  // a command link returns its own ModalResult
  for i := 0 to tdlMain.Buttons.Count - 1 do
    if tdlMain.Buttons[i].ModalResult = aModalResult then
      Result := StringReplace(tdlMain.Buttons[i].Caption, '&', '',
        [rfReplaceAll]);
end;

procedure TFormMain.btnTaskDialogClick(Sender: TObject);
begin
  if tdlMain.Execute then
    DoLog(Format('Task dialog: %s, radio %d, verification %s.',
      [DoResultName(tdlMain.ModalResult), tdlMain.RadioIndex,
      BoolToStr(tdlMain.Verified, True)]))
  else
    DoLog('Task dialog: cancelled (' + DoResultName(tdlMain.ModalResult)
      + ').');
end;

procedure TFormMain.tdlMainButtonClicked(Sender: TObject;
  aModalResult: Integer; var aCanClose: Boolean);
begin
  DoLog('OnButtonClicked: ' + DoResultName(aModalResult));
end;

procedure TFormMain.tdlMainRadioClicked(Sender: TObject; aIndex: Integer);
begin
  DoLog('OnRadioClicked: ' + StringReplace(tdlMain.Radios[aIndex].Caption, '&',
    '', [rfReplaceAll]));
end;

procedure TFormMain.tdlMainVerificationClicked(Sender: TObject;
  aChecked: Boolean);
begin
  DoLog('OnVerificationClicked: ' + BoolToStr(aChecked, True));
end;

procedure TFormMain.tdlMainExpanded(Sender: TObject; aChecked: Boolean);
begin
  DoLog('OnExpanded: ' + BoolToStr(aChecked, True));
end;

procedure TFormMain.tdlMainClose(Sender: TObject; aModalResult: Integer;
  aReason: TsgcTaskDialogCloseReason);
var
  vReason: string;
begin
  case aReason of
    ndrButton:
      vReason := 'a button';
    ndrCancel:
      vReason := 'cancel';
    ndrTimeout:
      vReason := 'the timeout';
  else
    vReason := 'code';
  end;
  DoLog('OnClose: closed by ' + vReason);
end;

procedure TFormMain.btnProgressClick(Sender: TObject);
var
  vDone: Boolean;
begin
  tdlProgress.ProgressPosition := 0;
  tdlProgress.Text := 'Copying the project files to the backup folder.';
  tmrProgress.Enabled := True;
  try
    vDone := tdlProgress.Execute;
  finally
    tmrProgress.Enabled := False;
  end;
  if vDone then
    DoLog('Progress dialog: all the files are copied.')
  else
    DoLog(Format('Progress dialog: cancelled at %d percent.',
      [tdlProgress.ProgressPosition]));
end;

procedure TFormMain.tmrProgressTimer(Sender: TObject);
begin
  if not tdlProgress.Controller.Showing then
    Exit;
  if tdlProgress.ProgressPosition >= 100 then
  begin
    // done: the dialog closes by code with the OK result
    tmrProgress.Enabled := False;
    tdlProgress.Controller.Close(CS_NAVIGATION_MR_OK);
  end
  else
  begin
    tdlProgress.ProgressPosition := tdlProgress.ProgressPosition + 5;
    tdlProgress.Text := Format('Copying file %d of 20.',
      [tdlProgress.ProgressPosition div 5]);
  end;
end;

```

