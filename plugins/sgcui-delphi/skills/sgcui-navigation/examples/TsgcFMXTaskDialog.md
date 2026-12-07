# TsgcFMXTaskDialog - Example

Extracted from `frmMain.pas` in the **Navigation/FMX/Dialogs** demo: the interface `uses` clause, the `TsgcFMXTaskDialog` instance declarations and the routines that use them.

API reference: [TsgcFMXTaskDialog](../reference/api/TsgcFMXTaskDialog.md)
Source demo: `Navigation/FMX/Dialogs` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Layouts, FMX.ListBox, FMX.Edit, FMX.Memo,
{$IFDEF DXE7}
  FMX.Controls.Presentation,
{$ENDIF}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcUICore_ISA101, sgcUICore_Lang,
  sgcNavigation_Dialog, sgcNavigation_Dialog_FMX, sgcNavigation_Busy,
  sgcNavigation_Busy_FMX;

    tdlMain: TsgcFMXTaskDialog;
    tdlProgress: TsgcFMXTaskDialog;

function TFormMain.DoResultText(aModalResult: Integer): string;
begin
  case aModalResult of
    mrOk:
      Result := 'OK';
    mrCancel:
      Result := 'Cancel';
    mrAbort:
      Result := 'Abort';
    mrRetry:
      Result := 'Retry';
    mrIgnore:
      Result := 'Ignore';
    mrYes:
      Result := 'Yes';
    mrNo:
      Result := 'No';
    mrClose:
      Result := 'Close';
  else
    if (aModalResult >= CS_NAVIGATION_MR_CUSTOM) and
      (aModalResult - CS_NAVIGATION_MR_CUSTOM < tdlMain.Buttons.Count) then
      Result := tdlMain.Buttons[aModalResult - CS_NAVIGATION_MR_CUSTOM].Caption
    else
      Result := IntToStr(aModalResult);
  end;
end;

procedure TFormMain.btnTaskDialogClick(Sender: TObject);
begin
  // asynchronous on every platform: OnClose reports the result
  tdlMain.Show;
end;

procedure TFormMain.tdlMainRadioClicked(Sender: TObject; aIndex: Integer);
begin
  DoLog('Task dialog: format ' + tdlMain.Radios[aIndex].Caption);
end;

procedure TFormMain.tdlMainVerificationClicked(Sender: TObject;
  aChecked: Boolean);
begin
  DoLog('Task dialog: verification ' + BoolToStr(aChecked, True));
end;

procedure TFormMain.tdlMainClose(Sender: TObject; aModalResult: Integer;
  aReason: TsgcTaskDialogCloseReason);
var
  vFormat: string;
begin
  vFormat := 'none';
  if tdlMain.RadioIndex >= 0 then
    vFormat := tdlMain.Radios[tdlMain.RadioIndex].Caption;
  DoLog(Format('Task dialog: %s (reason %s), format %s, do not ask %s',
    [DoResultText(aModalResult), CS_REASONS[aReason], vFormat,
    BoolToStr(tdlMain.Verified, True)]));
end;

procedure TFormMain.btnProgressClick(Sender: TObject);
begin
  tdlProgress.ProgressPosition := 0;
  tdlProgress.Text := 'Starting';
  tdlProgress.Show;
  tmrProgress.Enabled := True;
end;

procedure TFormMain.tmrProgressTimer(Sender: TObject);
begin
  if not tdlProgress.IsShowing then
  begin
    tmrProgress.Enabled := False;
    Exit;
  end;
  tdlProgress.ProgressPosition := tdlProgress.ProgressPosition + 2;
  tdlProgress.Text := Format('%d percent done',
    [tdlProgress.ProgressPosition]);
  if tdlProgress.ProgressPosition >= tdlProgress.ProgressMax then
  begin
    tmrProgress.Enabled := False;
    tdlProgress.Controller.Close(mrOk);
  end;
end;

procedure TFormMain.tdlProgressClose(Sender: TObject; aModalResult: Integer;
  aReason: TsgcTaskDialogCloseReason);
begin
  tmrProgress.Enabled := False;
  if aModalResult = mrOk then
    DoLog('Progress dialog: completed')
  else
    DoLog(Format('Progress dialog: cancelled at %d percent',
      [tdlProgress.ProgressPosition]));
end;

```

