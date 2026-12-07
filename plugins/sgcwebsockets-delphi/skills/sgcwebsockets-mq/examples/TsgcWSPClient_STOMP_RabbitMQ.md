# TsgcWSPClient_STOMP_RabbitMQ - Example

Extracted from `uWebSocketClient.pas` in the **01.WebSocket_Quick_Start/02.WebSocket_Clients_APIs** demo: the interface `uses` clause, the `TsgcWSPClient_STOMP_RabbitMQ` instance declarations and the routines that use them.

API reference: [TsgcWSPClient_STOMP_RabbitMQ](../reference/api/TsgcWSPClient_STOMP_RabbitMQ.md)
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

    STOMP: TsgcWSPClient_STOMP_RabbitMQ;

procedure TfrmWebSocketClient.btnSubscribeSTOMPClick(Sender: TObject);
begin
  STOMP.SubscribeTopic(txtChannelSTOMP.Text);
end;

procedure TfrmWebSocketClient.btnUnSubscribeSTOMPClick(Sender: TObject);
begin
  STOMP.UnSubscribeTopic(txtChannelSTOMP.Text);
end;

procedure TfrmWebSocketClient.btnPublishSTOMPClick(Sender: TObject);
begin
  STOMP.PublishTopic(txtPublishChannelSTOMP.Text, txtPublishMessageSTOMP.Text);
end;

procedure TfrmWebSocketClient.DoClear;
begin
  MQTT.Client := nil;
  STOMP.Client := nil;
  SOCKETIO.Client := nil;
  PUSHER.Client := nil;
  SIGNALRCORE.Client := nil;
  DISCORD.Client := nil;
end;

procedure TfrmWebSocketClient.DoServerSTOMP(aItemIndex: Integer);
begin
  DoClear;
  STOMP.Client := WSClient;

  txtParameters.Text := '/';
  chkTLS.Checked := False;
  STOMP.Authentication.Enabled := False;
  STOMP.Authentication.Username := '';
  STOMP.Authentication.Password := '';

  case aItemIndex of
    0: // esegece.com
      begin
        txtHost.Text := 'www.sgcwebsockets.com';
        txtPort.Text := '15674';
        STOMP.Authentication.Enabled := True;
        STOMP.Authentication.Username := 'sgc';
        STOMP.Authentication.Password := 'sgc';
        txtParameters.Text := '/ws';
      end;
  end;
end;

procedure TfrmWebSocketClient.STOMPRabbitMQConnected
  (Connection: TsgcWSConnection; Headers: TsgcWSRabbitMQSTOMPHeadersConnected);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.STOMPRabbitMQDisconnected
  (Connection: TsgcWSConnection; Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.STOMPRabbitMQError(Connection: TsgcWSConnection;
  MessageText: string; Headers: TsgcWSRabbitMQSTOMPHeadersError);
begin
  DoLog('#error: ' + MessageText);
end;

procedure TfrmWebSocketClient.STOMPRabbitMQMessage(Connection: TsgcWSConnection;
  MessageText: string; Headers: TsgcWSRabbitMQSTOMPHeadersMessage;
  Subscription: TsgcWSBrokerSTOMPSubscriptionItem);
begin
  DoLog(MessageText);
end;

```

