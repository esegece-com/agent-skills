# TsgcWSPClient_AMQP1 - Example

Extracted from `uClientAMQP1.pas` in the **02.WebSocket_Protocols/11.AMQP1_Client** demo: the interface `uses` clause, the `TsgcWSPClient_AMQP1` instance declarations and the routines that use them.

API reference: [TsgcWSPClient_AMQP1](../reference/api/TsgcWSPClient_AMQP1.md)
Source demo: `02.WebSocket_Protocols/11.AMQP1_Client` (file `uClientAMQP1.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ComCtrls, Menus, StdCtrls, ExtCtrls,
  sgcWebSocket_Protocol_Base_Client, sgcWebSocket_Classes,
{$IFDEF SGC_WS_CLIENT}
  sgcWebSocket, sgcWebSocket_Client,
{$ELSE}
  sgcTCP_Client_WS,
{$ENDIF}
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_Protocol_AMQP1_Client, sgcAMQP1_Classes, sgcBase_Classes,
  sgcSocket_Classes, sgcTCP_Classes, sgcWebSocket_Classes_SyncObjs,
  sgcAMQP1_Frames, sgcAMQP1_Session, sgcAMQP1_Message;

    AMQP1: TsgcWSPClient_AMQP1;

procedure TfrmClientAMQP1.DoCreateClient;
begin
  // ... TsgcWebSocketClient can run AMQP on plain TCP and on WebSockets, but it
  // only exists from the Standard edition, below use the plain TCP client
{$IFDEF SGC_WS_CLIENT}
  WSClient := TsgcWebSocketClient.Create(Self);
{$ELSE}
  WSClient := TsgcTCPClient.Create(Self);
{$ENDIF}
  // ... connection
  WSClient.Host := 'www.esegece.com';
  WSClient.Port := 5672;
  WSClient.TLS := False;
  WSClient.ConnectTimeout := 0;
  WSClient.ReadTimeout := -1;
  WSClient.WriteTimeout := 0;
  WSClient.NotifyEvents := neAsynchronous;

  // ... heartbeat
  WSClient.HeartBeat.Enabled := True;
  WSClient.HeartBeat.HeartBeatType := hbtAlways;
  WSClient.HeartBeat.Interval := 30;
  WSClient.HeartBeat.Timeout := 0;

  // ... watchdog
  WSClient.WatchDog.Enabled := False;
  WSClient.WatchDog.Interval := 10;
  WSClient.WatchDog.Attempts := 0;

  // ... proxy
  WSClient.Proxy.Enabled := False;
  WSClient.Proxy.ProxyType := pxyHTTP;
  WSClient.Proxy.Port := 8080;

  // ... queues
  WSClient.QueueOptions.Text.Level := qmNone;
  WSClient.QueueOptions.Binary.Level := qmNone;
  WSClient.QueueOptions.Ping.Level := qmNone;

  // ... misc
  WSClient.LogFile.Enabled := False;
  WSClient.Throttle.Enabled := False;
  WSClient.Throttle.BitsPerSec := 0;

  // ... tls
  WSClient.TLSOptions.VerifyCertificate := False;
  WSClient.TLSOptions.VerifyDepth := 0;
  WSClient.TLSOptions.Version := tlsUndefined;
  WSClient.TLSOptions.IOHandler := iohNativeTLS;
  WSClient.TLSOptions.OpenSSL_Options.APIVersion := oslAPI_1_0;
  WSClient.TLSOptions.OpenSSL_Options.LibPath := oslpNone;
  WSClient.TLSOptions.OpenSSL_Options.UnixSymLinks := oslsSymLinksDefault;

{$IFDEF SGC_WS_CLIENT}
  // ... websocket only
  WSClient.Options.CleanDisconnect := False;
  WSClient.Options.FragmentedMessages := frgOnlyBuffer;
  WSClient.Options.Parameters := '/ws';
  WSClient.Options.RaiseDisconnectExceptions := True;
  WSClient.Options.ValidateUTF8 := False;
  WSClient.Specifications.RFC6455 := True;
  WSClient.Authentication.Enabled := False;
  WSClient.Extensions.DeflateFrame.Enabled := False;
  WSClient.Extensions.PerMessage_Deflate.Enabled := False;
  WSClient.LoadBalancer.Enabled := False;
{$ENDIF}
  WSClient.OnException := WSClientException;

  AMQP1.Client := WSClient;
end;

procedure TfrmClientAMQP1.AMQP1AMQPBeforeReadFrame(Sender: TObject;
  const aFrame: TsgcAMQP1Frame; var Handled: Boolean);
begin
  Handled := False;
end;

procedure TfrmClientAMQP1.AMQP1AMQPBeforeWriteFrame(Sender: TObject;
  const aFrame: TsgcAMQP1Frame; var Handled: Boolean);
begin
  Handled := False;
end;

procedure TfrmClientAMQP1.AMQP1AMQPClose(Sender: TObject;
  const aError: TsgcAMQP1FrameError);
begin
  DoLog('#close: ' + aError.Condition + ' ' + aError.Description + ' ' +
    aError.Info);
end;

procedure TfrmClientAMQP1.AMQP1AMQPConnect(Sender: TObject;
  const aOpen: TsgcAMQP1FrameOpen);
begin
  DoLog('#connect: ' + aOpen.Properties);
end;

procedure TfrmClientAMQP1.AMQP1AMQPDisconnect(Sender: TObject;
  const aCode: Integer);
begin
  Sessions.Clear;
  ReceiverLinks.Clear;
  SenderLinks.Clear;
  listSessions.Clear;
  listReceiverLinks.Clear;
  listSenderLinks.Clear;

  DoLog('#disconnect');
end;

procedure TfrmClientAMQP1.AMQP1AMQPException(Sender: TObject; E: Exception);
begin
  DoLog('#exception: ' + E.Message);
end;

procedure TfrmClientAMQP1.AMQP1AMQPLinkClose(Sender: TObject;
  const aSession: TsgcAMQP1Session; const aLink: TsgcAMQP1Link;
  const aDetach: TsgcAMQP1FrameDetach);
var
  vSession, vLink: string;
  vMode: TsgcAMQP1LinkMode;
begin
  vSession := aSession.ID;
  vLink := aLink.Name;
  vMode := aLink.Mode;
  DoLog('#link-close: ' + vLink);

  TThread.Queue(nil, procedure
    var
      i: Integer;
    begin
      case vMode of
        amqp1lnkReceiver:
          begin
            i := ReceiverLinks.IndexOf(vSession +
              ReceiverLinks.NameValueSeparator + vLink);
            if i > -1 then
            begin
              ReceiverLinks.Delete(i);
              DoListReceiverLinks(vSession);
            end;
          end;
        amqp1lnkSender:
          begin
            i := SenderLinks.IndexOf(vSession +
              SenderLinks.NameValueSeparator + vLink);
            if i > -1 then
            begin
              SenderLinks.Delete(i);
              DoListSenderLinks(vSession);
            end;
          end;
      end;
    end);
end;

procedure TfrmClientAMQP1.AMQP1AMQPLinkOpen(Sender: TObject;
const aSession: TsgcAMQP1Session; const aLink: TsgcAMQP1Link;
const aAttach: TsgcAMQP1FrameAttach);
begin
  DoLog('#link-open: ' + aLink.Name);

  TThread.Queue(nil, procedure
    begin
      case aLink.Mode of
        amqp1lnkReceiver:
          begin
            ReceiverLinks.Add(aSession.ID + ReceiverLinks.NameValueSeparator +
              aLink.ID);
            DoListReceiverLinks(aSession.ID);
          end;
        amqp1lnkSender:
          begin
            SenderLinks.Add(aSession.ID + SenderLinks.NameValueSeparator +
              aLink.ID);
            DoListSenderLinks(aSession.ID);
          end;
      end;
    end);
end;

procedure TfrmClientAMQP1.AMQP1AMQPMessage(Sender: TObject;
const aSession: TsgcAMQP1Session; const aLink: TsgcAMQP1ReceiverLink;
const aMessage: TsgcAMQP1Message;
var DeliveryState: TsgcAMQP1MessageDeliveryState);
begin
  case aMessage.ApplicationData.ValueType of
    amqp1adtData:
      DoLog(sgcBytesToStringRaw(aMessage.ApplicationData.Data.Binary));
    amqp1adtAmqpValue:
      DoLog(aMessage.ApplicationData.AMQPValue.Value);
  end;
end;

procedure TfrmClientAMQP1.AMQP1AMQPMessageSent(Sender: TObject;
const aSession: TsgcAMQP1Session; const aLink: TsgcAMQP1SenderLink;
const aMessageId: string);
begin
  DoLog('#message-sent: ' + aMessageId);
end;

procedure TfrmClientAMQP1.AMQP1AMQPMessageSentAck(Sender: TObject;
const aSession: TsgcAMQP1Session; const aLink: TsgcAMQP1SenderLink;
const aMessageId: string; const aDeliveryState: TsgcAMQP1FrameDeliveryStates;
const aDisposition: TsgcAMQP1FrameDisposition);

var
  vMessageId: string;
begin
  vMessageId := aMessageId;
  case aDeliveryState of
    amqp1fdtsAccepted:
      DoLog('#msg-accepted: ' + vMessageId);
    amqp1fdtsRejected:
      DoLog('#msg-rejected: ' + vMessageId + ' ' + TsgcAMQP1FrameRejected
        (aDisposition.State).Error.Condition + ' ' + TsgcAMQP1FrameRejected
        (aDisposition.State).Error.Description);
    amqp1fdtsReleased:
      DoLog('#msg-released: ' + vMessageId);
    amqp1fdtsModified:
      DoLog('#msg-modified: ' + vMessageId + ' ' + TsgcAMQP1FrameModified
        (aDisposition.State).MessageAnnotations);
    amqp1fdtsReceived:
      DoLog('#msg-received: ' + vMessageId);
  end;
end;

procedure TfrmClientAMQP1.AMQP1AMQPSASLAuthentication(Sender: TObject;
aCode: TsgcAMQP1SaslCode; const aDescription: string; var Handled: Boolean);
begin
  DoLog('#sasl-authentication: ' + aDescription);
end;

{ ... truncated, see the full demo at 02.WebSocket_Protocols/11.AMQP1_Client/uClientAMQP1.pas }
```

