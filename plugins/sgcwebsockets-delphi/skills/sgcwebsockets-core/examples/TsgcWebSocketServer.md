# TsgcWebSocketServer - Example

Extracted from `fServer.pas` in the **01.WebSocket_Quick_Start/03.Real_Time_Monitor** demo: the interface `uses` clause, the `TsgcWebSocketServer` instance declarations and the routines that use them.

API reference: [TsgcWebSocketServer](../reference/api/TsgcWebSocketServer.md)
Source demo: `01.WebSocket_Quick_Start/03.Real_Time_Monitor` (file `fServer.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, DB, Grids, DBGrids, DBClient, Math, Activex,
  // sgc
  sgcWebSocket_Server, sgcWebSocket,  sgcWebSocket_Classes,
  sgcWebSocket_Protocols,
  sgcWebSocket_Protocol_sgc_Server, sgcWebSocket_Protocol_Base_Server;

    WSServer: TsgcWebSocketServer;

procedure TfrmServer.btnStartClick(Sender: TObject);
begin
  if not WSServer.Active then
  begin
    WSServer.Active := True;
    Timer1.Enabled := True;
    memoLog.Lines.Add('#started');
  end;
end;

procedure TfrmServer.btnStopClick(Sender: TObject);
begin
  if WSServer.Active then
  begin
    Timer1.Enabled := False;
    WSServer.Active := False;
    memoLog.Lines.Add('#stopped');
  end;
end;

procedure TfrmServer.WSServer_sgcMessage(Connection: TsgcWSConnection;
    const Text: string);
begin
  memoLog.Lines.Add('Message Received (' + Connection.Guid + '): ' + Text);
end;

procedure TfrmServer.WSServer_sgcSubscription(Connection:
    TsgcWSConnection; const Subscription: string);
begin
  memoLog.Lines.Add('Subscribed: ' + Connection.Guid + ':' + Subscription);
end;

procedure TfrmServer.WSServer_sgcUnSubscription(Connection:
    TsgcWSConnection; const Subscription: string);
begin
  memoLog.Lines.Add('Unsubscribed: ' + Connection.Guid + ':' + Subscription);
end;

procedure TfrmServer.Timer1Timer(Sender: TObject);
var
  i: Integer;
begin
  if WSServer.Count > 0 then
  begin
    i := RandomRange(1, 5);
    case i of
      1: WSServer_sgc.Publish(IntToStr(cpu), 'cpu');
      2: WSServer_sgc.Publish(IntToStr(memory), 'memory');
      3: WSServer_sgc.Publish(IntToStr(network), 'network');
    end;
  end;
end;

procedure TfrmServer.WSServer_sgcConnect(Connection: TsgcWSConnection);
begin
  memoLog.Lines.Add('Connected: ' + Connection.Guid);
end;

procedure TfrmServer.WSServer_sgcDisconnect(Connection: TsgcWSConnection; Code:
    Integer);
begin
  memoLog.Lines.Add('Disconnected (' + IntToStr(Code) + '): ' + Connection.Guid);
end;

procedure TfrmServer.WSServer_sgcError(Connection: TsgcWSConnection; const
    Error: string);
begin
  memoLog.Lines.Add('Error: ' + Connection.Guid + ':' + Error);
end;

```

