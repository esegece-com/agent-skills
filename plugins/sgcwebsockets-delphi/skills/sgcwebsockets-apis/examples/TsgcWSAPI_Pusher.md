# TsgcWSAPI_Pusher - Example

Extracted from `uWebSocketClient.pas` in the **01.WebSocket_Quick_Start/02.WebSocket_Clients_APIs** demo: the interface `uses` clause, the `TsgcWSAPI_Pusher` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Pusher](../reference/api/TsgcWSAPI_Pusher.md)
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

    PUSHER: TsgcWSAPI_Pusher;

procedure TfrmWebSocketClient.btnPublishPUSHERClick(Sender: TObject);
begin
  case cboPusherChannelTypes.ItemIndex of
    0: PUSHER.Publish(txtEventPUSHER.Text, txtChannelPUSHER.Text, pscPublicChannel, txtPublishPUSHER.Text);
    1: PUSHER.Publish(txtEventPUSHER.Text, txtChannelPUSHER.Text, pscPrivateChannel, txtPublishPUSHER.Text);
    2: PUSHER.Publish(txtEventPUSHER.Text, txtChannelPUSHER.Text, pscPresenceChannel, txtPublishPUSHER.Text);
    3: PUSHER.Publish(txtEventPUSHER.Text, txtChannelPUSHER.Text, pscCacheChannel, txtPublishPUSHER.Text);
    4: PUSHER.Publish(txtEventPUSHER.Text, txtChannelPUSHER.Text, pscPrivateCacheChannel, txtPublishPUSHER.Text);
    5: PUSHER.Publish(txtEventPUSHER.Text, txtChannelPUSHER.Text, pscPresenceCacheChannel, txtPublishPUSHER.Text);
    6: PUSHER.Publish(txtEventPUSHER.Text, txtChannelPUSHER.Text, pscPrivateEncryptedChannel, txtPublishPUSHER.Text);
    7: PUSHER.Publish(txtEventPUSHER.Text, txtChannelPUSHER.Text, pscPrivateEncryptedCacheChannel, txtPublishPUSHER.Text);
  end;
end;

procedure TfrmWebSocketClient.btnSubscribePUSHERClick(Sender: TObject);
begin
  case cboPusherChannelTypes.ItemIndex of
    0: PUSHER.Subscribe(txtChannelPUSHER.Text, pscPublicChannel);
    1: PUSHER.Subscribe(txtChannelPUSHER.Text, pscPrivateChannel);
    2: PUSHER.Subscribe(txtChannelPUSHER.Text, pscPresenceChannel, '{"user_id": "1234", "user_info": {"name": "Phil Leggetter"}}');
    3: PUSHER.Subscribe(txtChannelPUSHER.Text, pscCacheChannel);
    4: PUSHER.Subscribe(txtChannelPUSHER.Text, pscPrivateCacheChannel);
    5: PUSHER.Subscribe(txtChannelPUSHER.Text, pscPresenceCacheChannel, '{"user_id": "1234", "user_info": {"name": "Phil Leggetter"}}');
    6: PUSHER.Subscribe(txtChannelPUSHER.Text, pscPrivateEncryptedChannel);
    7: PUSHER.Subscribe(txtChannelPUSHER.Text, pscPrivateEncryptedCacheChannel);
  end;
end;

procedure TfrmWebSocketClient.btnUnSubscribePUSHERClick(Sender: TObject);
begin
  case cboPusherChannelTypes.ItemIndex of
    0: PUSHER.UnSubscribe(txtChannelPUSHER.Text, pscPublicChannel);
    1: PUSHER.UnSubscribe(txtChannelPUSHER.Text, pscPrivateChannel);
    2: PUSHER.UnSubscribe(txtChannelPUSHER.Text, pscPresenceChannel);
    3: PUSHER.UnSubscribe(txtChannelPUSHER.Text, pscCacheChannel);
    4: PUSHER.UnSubscribe(txtChannelPUSHER.Text, pscPrivateCacheChannel);
    5: PUSHER.UnSubscribe(txtChannelPUSHER.Text, pscPresenceCacheChannel);
    6: PUSHER.UnSubscribe(txtChannelPUSHER.Text, pscPrivateEncryptedChannel);
    7: PUSHER.UnSubscribe(txtChannelPUSHER.Text, pscPrivateEncryptedCacheChannel);
  end;
end;

procedure TfrmWebSocketClient.btnPUSHERGetChannelsClick(Sender: TObject);
begin
  DoLog(PUSHER.GetChannels);
end;

procedure TfrmWebSocketClient.btnPUSHERGetUsersClick(Sender: TObject);
begin
  DoLog(PUSHER.GetUsers(txtPUSHERChannelREST.Text));
end;

procedure TfrmWebSocketClient.btnPUSHERTriggerEventClick(Sender: TObject);
begin
  DoLog(PUSHER.TriggerEvent(txtPUSHEREventREST.Text, txtPUSHERChannelREST.Text, txtPUSHERDataREST.Text));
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

procedure TfrmWebSocketClient.DoServerPUSHER;
begin
  DoClear;
  PUSHER.Pusher.AppId := txtAppIdPUSHER.Text;
  PUSHER.Pusher.Cluster := txtClusterPUSHER.Text;
  // cluster where is located your pusher account
  PUSHER.Pusher.Key := txtKeyPUSHER.Text; // your pusher api key
  PUSHER.Pusher.Name := txtNamePUSHER.Text;
  // optional, name of your application
  PUSHER.Pusher.Version := txtVersionPUSHER.Text;
  // optional, version of your application
  PUSHER.Pusher.TLS := chkTLSPUSHER.Checked; // if encrypted, set to True
  PUSHER.Pusher.Secret := txtSecretPUSHER.Text;
  // pusher secret string (needed for private and absence channels)
  PUSHER.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := True;
end;

procedure TfrmWebSocketClient.PUSHERDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.PUSHERPusherConnect(Sender: TObject;
  Socket_id: string; Timeout: Integer);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.PUSHERPusherError(Sender: TObject; Code: Integer;
  Msg: string);
begin
  DoLog('#error: ' + IntToStr(Code) + ' ' + Msg);
end;

procedure TfrmWebSocketClient.PUSHERPusherEvent(Sender: TObject;
  Event, Channel, Data: string);
begin
  DoLog(Event + ' ' + Channel + ' ' + Data);
end;

procedure TfrmWebSocketClient.PUSHERPusherSubscribe(Sender: TObject;
  Channel, Data: string);
begin
  DoLog('#subscribed: ' + Channel + ' ' + Data);
end;

procedure TfrmWebSocketClient.PUSHERPusherMemberAdded(Sender: TObject;
  Channel, UserId, UserInfo: string);
begin
  DoLog('#member added: ' + Channel + ' UserId=' + UserId + ' ' + UserInfo);
end;

procedure TfrmWebSocketClient.PUSHERPusherMemberRemoved(Sender: TObject;
  Channel, UserId, UserInfo: string);
begin
  DoLog('#member removed: ' + Channel + ' UserId=' + UserId + ' ' + UserInfo);
end;

procedure TfrmWebSocketClient.PUSHERPusherSubscriptionCount(Sender: TObject;
  Channel: string; SubscriptionCount: Integer);
begin
  DoLog('#subscription count: ' + Channel + ' Count=' + IntToStr(SubscriptionCount));
end;

procedure TfrmWebSocketClient.PUSHERPusherCacheMiss(Sender: TObject;
  Channel: string);
begin
  DoLog('#cache miss: ' + Channel);
end;

procedure TfrmWebSocketClient.btnPUSHERBatchEventsClick(Sender: TObject);
begin
  DoLog(PUSHER.TriggerBatchEvents(txtPUSHERBatchREST.Text));
end;

procedure TfrmWebSocketClient.btnPUSHERTerminateUserClick(Sender: TObject);
begin
  DoLog(PUSHER.TerminateUserConnections(txtPUSHERUserIdREST.Text));
end;

```

