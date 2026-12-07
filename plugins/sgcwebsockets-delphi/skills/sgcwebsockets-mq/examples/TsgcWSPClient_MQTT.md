# TsgcWSPClient_MQTT - Example

Extracted from `uWebSocketClient.pas` in the **01.WebSocket_Quick_Start/02.WebSocket_Clients_APIs** demo: the interface `uses` clause, the `TsgcWSPClient_MQTT` instance declarations and the routines that use them.

API reference: [TsgcWSPClient_MQTT](../reference/api/TsgcWSPClient_MQTT.md)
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

    MQTT: TsgcWSPClient_MQTT;

procedure TfrmWebSocketClient.btnSubscribeMQTTClick(Sender: TObject);
begin
  MQTT.Subscribe(txtChannelMQTT.Text);
end;

procedure TfrmWebSocketClient.btnUnsubscribeMQTTClick(Sender: TObject);
begin
  MQTT.Unsubscribe(txtChannelMQTT.Text);
end;

procedure TfrmWebSocketClient.btnPublishMQTTClick(Sender: TObject);
begin
  MQTT.Publish(txtPublishChannelMQTT.Text, txtPublishMessageMQTT.Text,
    TmqttQoS(cboQoSMQTT.itemIndex), chkRetainMQTT.Checked);
end;

procedure TfrmWebSocketClient.btnPingMQTTClick(Sender: TObject);
begin
  MQTT.Ping;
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

procedure TfrmWebSocketClient.DoServerAWSAppSync;
begin
  DoClear;
  MQTT.Client := WSClient;

  txtParameters.Text := '/';
  chkTLS.Checked := False;
  MQTT.Authentication.Enabled := False;
  MQTT.Authentication.Username := '';
  MQTT.Authentication.Password := '';
end;

procedure TfrmWebSocketClient.DoServerMQTT(aItemIndex: Integer);
begin
  DoClear;
  MQTT.Client := WSClient;

  txtParameters.Text := '/';
  chkTLS.Checked := False;
  MQTT.Authentication.Enabled := False;
  MQTT.Authentication.Username := '';
  MQTT.Authentication.Password := '';
  MQTT.MQTTVersion := mqtt311;

  case aItemIndex of
    0: // esegece.com
      begin
        txtHost.Text := 'www.sgcwebsockets.com';
        txtPort.Text := '15675';
        txtParameters.Text := '/ws';
        MQTT.Authentication.Enabled := True;
        MQTT.Authentication.Username := 'sgc';
        MQTT.Authentication.Password := 'sgc';
      end;
    1: // test.mosquitto.org
      begin
        txtHost.Text := 'test.mosquitto.org';
        txtPort.Text := '1883';
        chkTLS.Checked := False;
        chkOverWebSocket.Checked := False;
      end;
    2: // mqtt.fluux.io
      begin
        txtHost.Text := 'mqtt.fluux.io';
        txtPort.Text := '1883';
        chkTLS.Checked := False;
        chkOverWebSocket.Checked := False;
        MQTT.MQTTVersion := mqtt5;
      end;
    3: // broker.hivemq.com
      begin
        txtHost.Text := 'broker.mqttdashboard.com';
        txtPort.Text := '8000';
        txtParameters.Text := '/mqtt';
        chkTLS.Checked := False;
        chkOverWebSocket.Checked := True;
        MQTT.MQTTVersion := mqtt5;
      end;
  end;
end;

procedure TfrmWebSocketClient.MQTTMQTTBeforeConnect
  (Connection: TsgcWSConnection; var aCleanSession: Boolean;
  var aClientIdentifier: string);
begin
  if FMQTTClientId <> '' then
  begin
    aClientIdentifier := FMQTTClientId;
    FMQTTClientId := '';
  end;
end;

procedure TfrmWebSocketClient.MQTTMQTTConnect(Connection: TsgcWSConnection;
  const Session: Boolean; const ReasonCode: Integer; const ReasonName: string;
  const ConnectProperties: TsgcWSMQTTCONNACKProperties);
begin
  DoLog('#connected');
  chkTLS.Enabled := False;
  chkCompressed.Enabled := False;
  if FMQTTSubscribeTopic <> '' then
  begin
    MQTT.Subscribe(FMQTTSubscribeTopic);
    FMQTTSubscribeTopic := '';
  end;
end;

procedure TfrmWebSocketClient.MQTTMQTTDisconnect(Connection: TsgcWSConnection;
  ReasonCode: Integer; const ReasonName: string;
  DisconnectProperties: TsgcWSMQTTDISCONNECTProperties);
begin
  DoLog('#disconnected');
  chkTLS.Enabled := True;
  chkCompressed.Enabled := True;
end;

procedure TfrmWebSocketClient.MQTTMQTTPing(Connection: TsgcWSConnection);
begin
  DoLog('#ping');
end;

procedure TfrmWebSocketClient.MQTTMQTTPubAck(Connection: TsgcWSConnection;
  aPacketIdentifier: Word; ReasonCode: Integer; const ReasonName: string;
  PubAckProperties: TsgcWSMQTTPUBACKProperties);
begin
  DoLog('#PubAck: ' + IntToStr(aPacketIdentifier));
end;

procedure TfrmWebSocketClient.MQTTMQTTPubComp(Connection: TsgcWSConnection;
  aPacketIdentifier: Word; ReasonCode: Integer; const ReasonName: string;
  PubCompProperties: TsgcWSMQTTPUBCOMPProperties);
begin
  DoLog('#PubComp: ' + IntToStr(aPacketIdentifier));
end;

procedure TfrmWebSocketClient.MQTTMQTTPublish(Connection: TsgcWSConnection;
  aTopic, aText: string; PublishProperties: TsgcWSMQTTPublishProperties);
begin
  DoLog(aTopic + ': ' + aText);
end;

procedure TfrmWebSocketClient.MQTTMQTTPubRec(Connection: TsgcWSConnection;
  aPacketIdentifier: Word; ReasonCode: Integer; const ReasonName: string;
  PubRecProperties: TsgcWSMQTTPUBRECProperties);
begin
  DoLog('#PubRec: ' + IntToStr(aPacketIdentifier));
end;

procedure TfrmWebSocketClient.MQTTMQTTSubscribe(Connection: TsgcWSConnection;
  aPacketIdentifier: Word; aCodes: TsgcWSSUBACKS;
  SubscribeProperties: TsgcWSMQTTSUBACKProperties);
begin
  DoLog('#Subscribe: ' + IntToStr(aPacketIdentifier));
end;

procedure TfrmWebSocketClient.MQTTMQTTUnSubscribe(Connection: TsgcWSConnection;
  aPacketIdentifier: Word; aCodes: TsgcWSUNSUBACKS;
  UnsubscribeProperties: TsgcWSMQTTUNSUBACKProperties);
begin
  DoLog('#UnSubscribe: ' + IntToStr(aPacketIdentifier));
end;

```

