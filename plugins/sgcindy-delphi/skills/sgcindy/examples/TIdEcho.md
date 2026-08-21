# TIdEcho - Example

Extracted from `fEchoClient.pas` in the **EchoClient** demo: the interface `uses` clause, the `TIdEcho` instance declarations and the routines that use them.

API reference: [TIdEcho](../reference/api/TIdEcho.md)
Source demo: `EchoClient` (file `fEchoClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls,
  IdBaseComponent, IdComponent, IdTCPConnection, IdTCPClient, IdEcho;

    fEchoClient: TIdEcho;

procedure TfrmEchoClient.FormCreate(Sender: TObject);
begin
  fEchoClient := TIdEcho.Create(nil);
end;

procedure TfrmEchoClient.FormDestroy(Sender: TObject);
begin
  if fEchoClient.Connected then
    fEchoClient.Disconnect;
  FreeAndNil(fEchoClient);
end;

procedure TfrmEchoClient.btnEchoClick(Sender: TObject);
var
  vReply: string;
begin
  memoLog.Lines.Clear;
  fEchoClient.Host := txtHost.Text;
  fEchoClient.Port := StrToIntDef(txtPort.Text, 7);
  try
    fEchoClient.Connect;
    DoLog('Connected to ' + fEchoClient.Host + ':' +
      IntToStr(fEchoClient.Port));
    vReply := fEchoClient.Echo(txtMessage.Text);
    DoLog('Sent: ' + txtMessage.Text);
    DoLog('Received: ' + vReply);
    fEchoClient.Disconnect;
    DoLog('Disconnected');
  except
    on E: Exception do
      DoLog('Error: ' + E.Message);
  end;
end;

```

