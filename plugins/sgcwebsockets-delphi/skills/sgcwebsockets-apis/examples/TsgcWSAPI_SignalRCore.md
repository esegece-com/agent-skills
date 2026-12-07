# TsgcWSAPI_SignalRCore - Example

Extracted from `uWebSocketClient.pas` in the **01.WebSocket_Quick_Start/02.WebSocket_Clients_APIs** demo: the interface `uses` clause, the `TsgcWSAPI_SignalRCore` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_SignalRCore](../reference/api/TsgcWSAPI_SignalRCore.md)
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

    SIGNALRCORE: TsgcWSAPI_SignalRCore;

procedure TfrmWebSocketClient.btnSignalRCoreCloseClick(Sender: TObject);
begin
  SIGNALRCORE.Close;
end;

procedure TfrmWebSocketClient.btnSignalRCoreSendMessageClick(Sender: TObject);
begin
  case cboSignalRCoreServer.itemIndex of
    0:
      SIGNALRCORE.Invoke('SendMessage', [txtSignalRCoreUser.Text,
        txtSignalRCoreMessage.Text]);
    1:
      SIGNALRCORE.Invoke('Send', [txtSignalRCoreMessage.Text]);
  end;
end;

procedure TfrmWebSocketClient.btnSignalRCoreStartStreamingClick
  (Sender: TObject);
var
  oCompletion: TSignalRCore_Completion;
begin
  if SIGNALRCORE.InvokeStreamAndWait('Counter', [10, 500], '1', oCompletion)
  then
    DoLog('#invoke stream ok: ' + oCompletion.Result)
  else
    DoLog('#invocke stream error: ' + oCompletion.Error);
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

procedure TfrmWebSocketClient.DoServerSIGNALRCORE(aItemIndex: Integer);
begin
  DoClear;
  SIGNALRCORE.Client := WSClient;
  case aItemIndex of
    0:
      begin
        SIGNALRCORE.SIGNALRCORE.Authentication.Enabled := False;
        SIGNALRCORE.SIGNALRCORE.Hub := '/Chathub';
        WSClient.Specifications.RFC6455 := True;

        txtHost.Text := 'www.esegece.com';
        txtPort.Text := '5000';
      end;
    1:
      begin
        SIGNALRCORE.SIGNALRCORE.Authentication.Enabled := True;
        SIGNALRCORE.SIGNALRCORE.Authentication.Authentication :=
          srcaRequestToken;
        SIGNALRCORE.SIGNALRCORE.Authentication.Username := 'mail@mail.com';
        SIGNALRCORE.SIGNALRCORE.Authentication.Password := 'secret';
        SIGNALRCORE.SIGNALRCORE.Authentication.RequestToken.PostFieldUsername
          := 'email';
        SIGNALRCORE.SIGNALRCORE.Authentication.RequestToken.PostFieldPassword :=
          'password';
        SIGNALRCORE.SIGNALRCORE.Authentication.RequestToken.PostFieldToken
          := 'token';
        SIGNALRCORE.SIGNALRCORE.Authentication.RequestToken.QueryFieldToken :=
          'access_token';
        SIGNALRCORE.SIGNALRCORE.Authentication.RequestToken.URL :=
          '/account/token';

        SIGNALRCORE.SIGNALRCORE.Hub := '/hubs/chat';
        WSClient.Specifications.RFC6455 := True;

        txtHost.Text := 'www.esegece.com';
        txtPort.Text := '5001';
      end;
  end;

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

```

