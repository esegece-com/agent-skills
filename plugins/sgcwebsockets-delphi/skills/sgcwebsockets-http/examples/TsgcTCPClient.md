# TsgcTCPClient - Example

Extracted from `uClientMQTT.pas` in the **02.WebSocket_Protocols/08.MQTT_Client** demo: the interface `uses` clause, the `TsgcTCPClient` instance declarations and the routines that use them.

API reference: [TsgcTCPClient](../reference/api/TsgcTCPClient.md)
Source demo: `02.WebSocket_Protocols/08.MQTT_Client` (file `uClientMQTT.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, sgcWebSocket_Classes,
{$IFDEF SGC_WS_CLIENT}
  sgcWebSocket, sgcWebSocket_Client,
{$ELSE}
  sgcTCP_Client_WS,
{$ENDIF}
  StdCtrls, ExtCtrls, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_Protocol_MQTT_Client, sgcWebSocket_Protocol_MQTT_Message,
  sgcBase_Classes, sgcTCP_Classes, sgcSocket_Classes;

    WSClient: TsgcTCPClient;

procedure TfrmClientPROTOCOL.FormCreate(Sender: TObject);
begin
  // ... create the client at runtime
{$IFDEF SGC_WS_CLIENT}
  WSClient := TsgcWebSocketClient.Create(Self);
{$ELSE}
  WSClient := TsgcTCPClient.Create(Self);
{$ENDIF}
  // ... connection
  WSClient.Host := 'www.esegece.com';
  WSClient.Port := 15675;
  WSClient.TLS := False;
  WSClient.ConnectTimeout := 0;
  WSClient.ReadTimeout := -1;
  WSClient.WriteTimeout := 0;
  // ... proxy
  WSClient.Proxy.Enabled := False;
  WSClient.Proxy.Port := 8080;
  WSClient.Proxy.ProxyType := pxyHTTP;
  // ... heartbeat
  WSClient.HeartBeat.Enabled := False;
  WSClient.HeartBeat.Interval := 300;
  WSClient.HeartBeat.Timeout := 0;
  // ... watchdog
  WSClient.WatchDog.Enabled := False;
  WSClient.WatchDog.Attempts := 0;
  WSClient.WatchDog.Interval := 10;
  // ... queue
  WSClient.QueueOptions.Text.Level := qmNone;
  WSClient.QueueOptions.Binary.Level := qmNone;
  WSClient.QueueOptions.Ping.Level := qmNone;
  // ... throttle
  WSClient.Throttle.Enabled := False;
  WSClient.Throttle.BitsPerSec := 0;
  // ... log
  WSClient.LogFile.Enabled := False;
  // ... tls
  WSClient.TLSOptions.VerifyCertificate := False;
  WSClient.TLSOptions.VerifyDepth := 0;
  WSClient.TLSOptions.Version := tlsUndefined;
  WSClient.TLSOptions.IOHandler := iohNativeTLS;
  WSClient.TLSOptions.OpenSSL_Options.APIVersion := oslAPI_1_0;
  WSClient.TLSOptions.OpenSSL_Options.LibPath := oslpNone;
  WSClient.TLSOptions.OpenSSL_Options.UnixSymLinks := oslsSymLinksDefault;
  WSClient.TLSOptions.SChannel_Options.CertStoreName := scsnMY;
  WSClient.TLSOptions.SChannel_Options.CertStorePath := scspStoreCurrentUser;
  // ... behaviour
  WSClient.NotifyEvents := neAsynchronous;
  WSClient.OnException := WSClientException;
{$IFDEF SGC_WS_CLIENT}
  // ... websocket only
  WSClient.Authentication.Enabled := False;
  WSClient.Authentication.URL.Enabled := True;
  WSClient.Authentication.Session.Enabled := True;
  WSClient.Authentication.Basic.Enabled := False;
  WSClient.Authentication.Token.Enabled := False;
  WSClient.Authentication.Token.AuthName := 'Bearer';
  WSClient.Extensions.DeflateFrame.Enabled := False;
  WSClient.Extensions.DeflateFrame.WindowBits := 15;
  WSClient.Extensions.PerMessage_Deflate.Enabled := False;
  WSClient.Extensions.PerMessage_Deflate.ClientMaxWindowBits := 15;
  WSClient.Extensions.PerMessage_Deflate.ClientNoContextTakeOver := False;
  WSClient.Extensions.PerMessage_Deflate.MemLevel := 1;
  WSClient.Extensions.PerMessage_Deflate.ServerMaxWindowBits := 15;
  WSClient.Extensions.PerMessage_Deflate.ServerNoContextTakeOver := False;
  WSClient.Options.CleanDisconnect := False;
  WSClient.Options.FragmentedMessages := frgOnlyBuffer;
  WSClient.Options.Parameters := '/ws';
  WSClient.Options.RaiseDisconnectExceptions := True;
  WSClient.Options.ValidateUTF8 := False;
  WSClient.Specifications.Drafts.Hixie76 := False;
  WSClient.Specifications.RFC6455 := True;
  WSClient.LoadBalancer.Enabled := False;
  WSClient.LoadBalancer.Port := 0;
  WSClient.LoadBalancer.TLS := False;
{$ELSE}
  // ... without the websocket client, the MQTT protocol runs over plain TCP,
  // ... so the websocket options are not available.
  chkWebSockets.Checked := False;
  chkWebSockets.Enabled := False;
  chkCompressed.Checked := False;
  chkCompressed.Enabled := False;
{$ENDIF}
  // ... attach the client to the MQTT protocol
  MQTT.Client := WSClient;

  // ... apply the selected server preset
  cboServersChange(nil);
end;

procedure TfrmClientPROTOCOL.btnStartClick(Sender: TObject);
begin
  if chkTLS.Checked then
    WSClient.Port := StrToInt(txtSSLPort.Text)
  else
    WSClient.Port := StrToInt(txtDefaultPort.Text);
  WSClient.Host := txtHost.Text;

  WSClient.TLS := chkTLS.Checked;

  WSClient.Proxy.Enabled := chkProxy.Checked;
  WSClient.Proxy.Username := txtProxyUsername.Text;
  WSClient.Proxy.Password := txtProxyPassword.Text;
  WSClient.Proxy.Host := txtProxyHost.Text;
  if txtProxyPort.Text <> '' then
    WSClient.Proxy.Port := StrToInt(txtProxyPort.Text);

{$IFDEF SGC_WS_CLIENT}
  WSClient.Specifications.RFC6455 := chkWebSockets.Checked;
  WSClient.Extensions.DeflateFrame.Enabled := chkCompressed.Checked;
{$ENDIF}
  // ... active
  WSClient.Active := True;
  if WSClient.Active then
    pnlClientOptions.Enabled := False;
end;

procedure TfrmClientPROTOCOL.btnStopClick(Sender: TObject);
begin
  WSClient.Active := False;

  if not WSClient.Active then
    pnlClientOptions.Enabled := True;
end;

procedure TfrmClientPROTOCOL.cboServersChange(Sender: TObject);
var
  vWebSockets: Boolean;
begin
{$IFDEF SGC_WS_CLIENT}
  vWebSockets := chkWebSockets.Checked;
{$ELSE}
  vWebSockets := False;
{$ENDIF}
  case cboServers.ItemIndex of
    0: // esegece.com
      begin
        txtHost.Text := 'www.esegece.com';
        if vWebSockets then
        begin
          // ... mqtt over websocket
          txtDefaultPort.Text := '15675';
          txtSSLPort.Text := '0';
        end
        else
        begin
          // ... plain mqtt (iana default ports)
          txtDefaultPort.Text := '1883';
          txtSSLPort.Text := '8883';
        end;
        chkTLS.Checked := False;
{$IFDEF SGC_WS_CLIENT}
        WSClient.Options.Parameters := '/ws';
{$ENDIF}
        MQTT.Authentication.Enabled := True;
        MQTT.Authentication.Username := 'sgc';
        MQTT.Authentication.Password := 'sgc';
      end;
    1: // broker.hivemq.com
      begin
        txtHost.Text := 'mqtt-dashboard.com';
        if vWebSockets then
        begin
          // ... mqtt over websocket
          txtDefaultPort.Text := '0';
          txtSSLPort.Text := '8884';
        end
        else
        begin
          // ... plain mqtt (iana default ports)
          txtDefaultPort.Text := '1883';
          txtSSLPort.Text := '8883';
        end;
        chkTLS.Checked := True;
        MQTT.Authentication.Enabled := False;
{$IFDEF SGC_WS_CLIENT}
        WSClient.Options.Parameters := '/mqtt';
{$ENDIF}
      end;
  end;
end;

procedure TfrmClientPROTOCOL.WSClientException(Connection: TsgcWSConnection;
  E: Exception);
begin
  memoLog.Lines.Add('#exception:' + E.Message);
end;

```

