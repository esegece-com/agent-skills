# TIdThreadComponent - Example

Extracted from `fTcpClient.pas` in the **TcpClient** demo: the interface `uses` clause, the `TIdThreadComponent` instance declarations and the routines that use them.

API reference: [TIdThreadComponent](../reference/api/TIdThreadComponent.md)
Source demo: `TcpClient` (file `fTcpClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, IdIOHandler, IdIOHandlerSocket,
  IdIOHandlerStack, IdSSL, IdSSLOpenSSL, IdBaseComponent, IdComponent, IdGlobal,
  IdTCPConnection, IdTCPClient, StdCtrls, IdSSLOpenSSLHeaders,
  IdThreadComponent, IdCTypes;

    IdThreadComponent1: TIdThreadComponent;

procedure TfrmTCPClient.IdTCPClient1Connected(Sender: TObject);
begin
  DoLog('#connected');

  IdThreadComponent1.Active := True;
end;

procedure TfrmTCPClient.IdTCPClient1Disconnected(Sender: TObject);
begin
  DoLog('#disconnected');
  IdThreadComponent1.Stop;
end;

procedure TfrmTCPClient.IdThreadComponent1Run(Sender: TIdThreadComponent);
var
    vText : string;
begin
  // ... read message from server
  Try
    vText := IdTCPClient1.IOHandler.ReadLn();

    // ... messages log
    DoLog('#received: ' + vText);
  Except
    // nothing
  End;
end;

```

