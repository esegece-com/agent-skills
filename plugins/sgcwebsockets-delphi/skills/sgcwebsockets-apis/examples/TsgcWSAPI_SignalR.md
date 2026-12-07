# TsgcWSAPI_SignalR - Example

Extracted from `uWebSocketClient.pas` in the **01.WebSocket_Quick_Start/02.WebSocket_Clients_APIs** demo: the interface `uses` clause, the `TsgcWSAPI_SignalR` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_SignalR](../reference/api/TsgcWSAPI_SignalR.md)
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

    SIGNALR: TsgcWSAPI_SignalR;

procedure TfrmWebSocketClient.btnSignalRNewUserClick(Sender: TObject);
begin
  SIGNALR.WriteData('{"H":"chathub","M":"Connect","A":["' + txtSignalRUser.Text
    + '"],"I":0}');
end;

procedure TfrmWebSocketClient.btnSignalRSendMessageClick(Sender: TObject);
begin
  SIGNALR.WriteData('{"H":"chathub","M":"Send","A":["' + txtSignalRMessage.Text
    + '"],"I":' + FormatDateTime('nnsszz', Now) + '}');
end;

procedure TfrmWebSocketClient.DoServerSIGNALR;
begin
  DoClear;
  SIGNALR.Client := WSClient;
  SIGNALR.SIGNALR.Hubs.Clear;
  SIGNALR.SIGNALR.Hubs.Add('chathub');
  WSClient.Specifications.RFC6455 := True;

  txtHost.Text := 'www.sgcwebsockets.com';
  txtPort.Text := '81';
  chkTLS.Checked := False;
  chkOverWebSocket.Checked := WSClient.Specifications.RFC6455;
end;

procedure TfrmWebSocketClient.SIGNALRCORESignalRCoreCancelInvocation
  (Sender: TObject; CancelInvocation: TSignalRCore_CancelInvocation);
begin
  DoLog('#Cancel Invocation: ' + CancelInvocation.InvocationId);
end;

procedure TfrmWebSocketClient.SIGNALRCORESignalRCoreClose(Sender: TObject;
  Close: TSignalRCore_Close);
begin
  DoLog('#closed: ' + Close.Error);
end;

procedure TfrmWebSocketClient.SIGNALRCORESignalRCoreCompletion(Sender: TObject;
  Completion: TSignalRCore_Completion);
begin
  DoLog('#Completion: ' + Completion.Result + ' ' + Completion.Error);
end;

procedure TfrmWebSocketClient.SIGNALRCORESignalRCoreConnect(Sender: TObject;
  Connect: TSignalRCore_Connect);
begin
  DoLog('#connected: ' + Connect.ConnectionId);
end;

procedure TfrmWebSocketClient.SIGNALRCORESignalRCoreDisconnect(Sender: TObject;
  CloseCode: Integer; CloseReason: string);
begin
  DoLog('#disconnected: ' + IntToStr(CloseCode) + ' ' + CloseReason);
end;

procedure TfrmWebSocketClient.SIGNALRCORESignalRCoreError(Sender: TObject;
  Error: TSignalRCore_Error);
begin
  DoLog('#error: ' + Error.Error);
end;

procedure TfrmWebSocketClient.SIGNALRCORESignalRCoreInvocation(Sender: TObject;
  Invocation: TSignalRCore_Invocation);
begin
  DoLog('#Invocation: ' + Invocation.Target + ' ' + Invocation.Arguments);
end;

procedure TfrmWebSocketClient.SIGNALRCORESignalRCoreKeepAlive(Sender: TObject);
begin
  DoLog('#keepalive');
end;

procedure TfrmWebSocketClient.SIGNALRCORESignalRCoreStreamInvocation
  (Sender: TObject; StreamInvocation: TSignalRCore_Invocation);
begin
  DoLog('#stream invocation: ' + StreamInvocation.Target + ' ' +
    StreamInvocation.Arguments);
end;

procedure TfrmWebSocketClient.SIGNALRCORESignalRCoreStreamItem(Sender: TObject;
  StreamItem: TSignalRCore_StreamItem; var Cancel: Boolean);
begin
  DoLog('#stream item: ' + StreamItem.Item);
end;

procedure TfrmWebSocketClient.SIGNALRSignalRConnect(Sender: TObject;
  MessageId, aData: string);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.SIGNALRSignalRDisconnect(Sender: TObject;
  aCloseCode: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.SIGNALRSignalRError(Sender: TObject;
  Error: string);
begin
  DoLog('#error: ' + Error);
end;

procedure TfrmWebSocketClient.SIGNALRSignalRKeepAlive(Sender: TObject);
begin
  DoLog('#keepalive');
end;

procedure TfrmWebSocketClient.SIGNALRSignalRMessage(Sender: TObject;
  MessageId, aData: string);
begin
  DoLog('[' + MessageId + '] ' + aData);
end;

procedure TfrmWebSocketClient.SIGNALRSignalRResult(Sender: TObject;
  InvocationId, Result, Error: string);
begin
  DoLog('[' + InvocationId + '] ' + Result + ' ' + Error);
end;

```

