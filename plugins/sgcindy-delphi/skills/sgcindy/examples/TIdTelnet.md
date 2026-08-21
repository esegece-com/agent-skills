# TIdTelnet - Example

Extracted from `fTelnetClient.pas` in the **TelnetClient** demo: the interface `uses` clause, the `TIdTelnet` instance declarations and the routines that use them.

API reference: [TIdTelnet](../reference/api/TIdTelnet.md)
Source demo: `TelnetClient` (file `fTelnetClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls,
  IdBaseComponent, IdComponent, IdTCPConnection, IdTCPClient, IdTelnet;

    FTelnet: TIdTelnet;

procedure TfrmTelnetClient.FormCreate(Sender: TObject);
begin
  FTelnet := TIdTelnet.Create(nil);
  FTelnet.OnDataAvailable := OnDataAvailable;
end;

procedure TfrmTelnetClient.FormDestroy(Sender: TObject);
begin
  FTelnet.Free;
end;

procedure TfrmTelnetClient.btnConnectClick(Sender: TObject);
begin
  FTelnet.Host := txtHost.Text;
  FTelnet.Port := StrToInt(txtPort.Text);
  FTelnet.Connect;
  DoLog('Connected to ' + txtHost.Text + ':' + txtPort.Text);
end;

procedure TfrmTelnetClient.btnDisconnectClick(Sender: TObject);
begin
  FTelnet.Disconnect;
  DoLog('Disconnected.');
end;

procedure TfrmTelnetClient.btnSendClick(Sender: TObject);
begin
  FTelnet.SendCh(txtCommand.Text + #13#10);
end;

procedure TfrmTelnetClient.OnDataAvailable(Sender: TIdTelnet;
  const Buffer: String);
begin
  DoLog(Buffer);
end;

```

