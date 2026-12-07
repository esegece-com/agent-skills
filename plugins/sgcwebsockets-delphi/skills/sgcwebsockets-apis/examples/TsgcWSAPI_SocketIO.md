# TsgcWSAPI_SocketIO - Example

Extracted from `uWebSocketClient.pas` in the **01.WebSocket_Quick_Start/02.WebSocket_Clients_APIs** demo: the interface `uses` clause, the `TsgcWSAPI_SocketIO` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_SocketIO](../reference/api/TsgcWSAPI_SocketIO.md)
Source demo: `01.WebSocket_Quick_Start/02.WebSocket_Clients_APIs` (file `uWebSocketClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls,
  // sgc
  sgcWebSocket_Classes, sgcWebSocket_Client, sgcWebSocket, StdCtrls,
  sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_Protocol_MQTT_Client, sgcWebSocket_Protocol_MQTT_Message,
  sgcWebSocket_Protocol_STOMP_RabbitMQ_Client,
  sgcWebSocket_Protocol_STOMP_Broker_Client, sgcWebSocket_Protocol_STOMP_Client,
  sgcWebSocket_API_SignalR, sgcWebSocket_APIs,
  sgcWebSocket_API_SocketIO, sgcWebSocket_API_Pusher,
  sgcWebSocket_API_SignalRCore, sgcBase_Classes,
  sgcTCP_Classes, sgcWebSocket_API_Discord,
  sgcHTTP_API_Coinbase, sgcHTTP_API_Kraken, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_Client_Base;

    SOCKETIO: TsgcWSAPI_SocketIO;

procedure TfrmWebSocketClient.DoClear;
begin
  MQTT.Client := nil;
  STOMP.Client := nil;
  SOCKETIO.Client := nil;
  PUSHER.Client := nil;
  SIGNALRCORE.Client := nil;
  DISCORD.Client := nil;
end;

procedure TfrmWebSocketClient.DoServerSOCKETIO;
begin
  DoClear;
  SOCKETIO.SocketIO.API := ioAPI0;
  SOCKETIO.Client := WSClient;

  txtHost.Text := 'www.sgcwebsockets.com';
  txtPort.Text := '3000';
  txtParameters.Text := '/';
  chkTLS.Checked := False;
  chkOverWebSocket.Checked := True;
end;

```

