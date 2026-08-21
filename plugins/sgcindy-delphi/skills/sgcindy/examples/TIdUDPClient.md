# TIdUDPClient - Example

Extracted from `fUDPClientServer.pas` in the **UDPClientServer** demo: the interface `uses` clause, the `TIdUDPClient` instance declarations and the routines that use them.

API reference: [TIdUDPClient](../reference/api/TIdUDPClient.md)
Source demo: `UDPClientServer` (file `fUDPClientServer.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls,
  IdBaseComponent, IdComponent, IdUDPBase, IdUDPClient, IdUDPServer,
  IdGlobal, IdSocketHandle;

    FUDPClient: TIdUDPClient;

procedure TfrmUDPClientServer.FormCreate(Sender: TObject);
begin
  FUDPServer := TIdUDPServer.Create(nil);
  FUDPServer.OnUDPRead := OnUDPRead;

  FUDPClient := TIdUDPClient.Create(nil);
end;

procedure TfrmUDPClientServer.FormDestroy(Sender: TObject);
begin
  FUDPClient.Free;
  FUDPServer.Active := False;
  FUDPServer.Free;
end;

procedure TfrmUDPClientServer.btnSendClick(Sender: TObject);
begin
  try
    FUDPClient.Host := txtTargetHost.Text;
    FUDPClient.Port := StrToInt(txtTargetPort.Text);
    FUDPClient.Send(txtMessage.Text);
    DoLog('Sent to ' + txtTargetHost.Text + ':' + txtTargetPort.Text + ' -> ' +
      txtMessage.Text);
  except
    on E: Exception do
      DoLog('Error sending: ' + E.Message);
  end;
end;

```

