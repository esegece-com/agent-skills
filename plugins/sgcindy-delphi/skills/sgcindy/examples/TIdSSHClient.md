# TIdSSHClient - Example

Extracted from `fSSHClient.pas` in the **SSHClient** demo: the interface `uses` clause, the `TIdSSHClient` instance declarations and the routines that use them.

API reference: [TIdSSHClient](../reference/api/TIdSSHClient.md)
Source demo: `SSHClient` (file `fSSHClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls,
  // sgc
  IdSSHClient, IdSSHTypes, IdSSHClasses, IdGlobal;

    fSSHClient: TIdSSHClient;

procedure TfrmSSHClient.FormCreate(Sender: TObject);
begin
  fSSHClient := TIdSSHClient.Create(nil);
  fSSHClient.OnSSHConnect := OnSSHConnect;
  fSSHClient.OnSSHDisconnect := OnSSHDisconnect;
  fSSHClient.OnSSHAuthSuccess := OnSSHAuthSuccess;
  fSSHClient.OnSSHChannelData := OnSSHChannelData;
  fSSHClient.OnSSHError := OnSSHError;
  fSSHClient.OnSSHHostKey := OnSSHHostKey;
end;

procedure TfrmSSHClient.FormDestroy(Sender: TObject);
begin
  if fSSHClient.Active then
    fSSHClient.Disconnect;
  FreeAndNil(fSSHClient);
end;

procedure TfrmSSHClient.OnSSHConnect(Sender: TObject);
begin
  DoLog('Connected to ' + fSSHClient.Host + ':' + IntToStr(fSSHClient.Port));
end;

procedure TfrmSSHClient.btnConnectClick(Sender: TObject);
begin
  memoLog.Lines.Clear;
  fSSHClient.Host := txtHost.Text;
  fSSHClient.Port := StrToIntDef(txtPort.Text, 22);
  fSSHClient.Authentication.Username := txtUsername.Text;
  fSSHClient.Authentication.Password := txtPassword.Text;
  DoLog('Connecting to ' + fSSHClient.Host + ':' +
    IntToStr(fSSHClient.Port) + '...');
  fSSHClient.Connect;
end;

procedure TfrmSSHClient.btnDisconnectClick(Sender: TObject);
begin
  fSSHClient.Disconnect;
end;

procedure TfrmSSHClient.btnExecuteClick(Sender: TObject);
var
  vResult: string;
begin
  if not fSSHClient.Active then
  begin
    DoLog('Not connected');
    Exit;
  end;
  if Trim(txtCommand.Text) = '' then
  begin
    DoLog('Please enter a command');
    Exit;
  end;
  DoLog('> ' + txtCommand.Text);
  try
    vResult := fSSHClient.Execute(txtCommand.Text);
    DoLog(vResult);
  except
    on E: Exception do
      DoLog('Execute error: ' + E.Message);
  end;
end;

```

