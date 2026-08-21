# TsgcWebSocketProxyServer - Example

Extracted from `fServerProxy.pas` in the **04.WebSocket_Other_Samples/05.Proxy_Server** demo: the interface `uses` clause, the `TsgcWebSocketProxyServer` instance declarations and the routines that use them.

API reference: [TsgcWebSocketProxyServer](../reference/api/TsgcWebSocketProxyServer.md)
Source demo: `04.WebSocket_Other_Samples/05.Proxy_Server` (file `fServerProxy.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, DB, Grids, DBGrids, DBClient,
  // sgc
  sgcWebSocket_Classes, sgcWebSocket_Server, sgcWebSocket_Server_Proxy,
  sgcWebSocket;

    WSServer: TsgcWebSocketProxyServer;

procedure TfrmServerProxy.btnStartClick(Sender: TObject);
begin
  if not WSServer.Active then
  begin
    WSServer.Active := True;
    btnStart.Enabled := False;
    btnStop.Enabled := True;
  end;
end;

procedure TfrmServerProxy.btnStopClick(Sender: TObject);
begin
  if WSServer.Active then
  begin
    WSServer.Active := False;
    btnStart.Enabled := True;
    btnStop.Enabled := False;
  end;
end;

```

