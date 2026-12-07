# TsgcWebSocketHTTPServer - Example

Extracted from `uServerChat.pas` in the **01.WebSocket_Quick_Start/01.Server_and_Client_Chat** demo: the interface `uses` clause, the `TsgcWebSocketHTTPServer` instance declarations and the routines that use them.

API reference: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)
Source demo: `01.WebSocket_Quick_Start/01.Server_and_Client_Chat` (file `uServerChat.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, HTTPApp, HTTPProd,
{$IFDEF SGC_INDY}sgcIdContext{$ELSE}IdContext{$ENDIF},
{$IFDEF SGC_INDY}sgcIdCustomHTTPServer{$ELSE}IdCustomHTTPServer{$ENDIF},
{$IFDEF SGC_INDY}sgcIdSSLOpenSSL{$ELSE}IdSSLOpenSSL{$ENDIF},
  sgcWebSocket_Classes, sgcWebSocket_Server, sgcWebSocket, sgcWebSocket_Const,
  sgcWebSocket_Classes_Indy, sgcBase_Classes, sgcTCP_Classes,
  sgcWebSocket_Types,
  sgcSocket_Classes;

    WSServer: TsgcWebSocketHTTPServer;

procedure TfrmServerChat.FormCreate(Sender: TObject);
begin
  btnStart.Click;
  WSServer.DocumentRoot := ExtractFilePath(Application.ExeName);
end;

procedure TfrmServerChat.btnStartClick(Sender: TObject);
begin
  if chkSSL.Checked then
    WSServer.Port := StrToInt(txtSSLPort.Text)
  else
    WSServer.Port := StrToInt(txtDefaultPort.Text);

  // ... bindings
  With WSServer.Bindings.Add do
  begin
    Port := StrToInt(txtDefaultPort.Text);
    IP := txtHost.Text;
  end;

  WSServer.HTTP2Options.Enabled := chkHTTP2.Checked;
  WSServer.HTTP3Options.Enabled := chkHTTP3.Checked;
  if WSServer.HTTP2Options.Enabled or WSServer.HTTP3Options.Enabled then
  begin
    // HTTP/2 and HTTP/3 require OpenSSL with TLS 1.3 and PEM certificates
    WSServer.SSLOptions.IOHandler := iohOpenSSL;
    if WSServer.HTTP3Options.Enabled then
      // HTTP/3 (QUIC) needs OpenSSL 3.5
      WSServer.SSLOptions.OpenSSL_Options.APIVersion := oslAPI_3_0
    else
      WSServer.SSLOptions.OpenSSL_Options.APIVersion := oslAPI_1_1;
    WSServer.SSLOptions.Version := tls1_3;
    WSServer.SSLOptions.CertFile := 'sgc.pem';
    WSServer.SSLOptions.KeyFile := 'sgc.pem';
    WSServer.SSLOptions.RootCertFile := 'sgc.pem';
    WSServer.SSLOptions.Password := '';
  end
  else
  begin
    case cboOpenSSLAPI.ItemIndex of
      0:
        begin
          WSServer.SSLOptions.IOHandler := iohOpenSSL;
          WSServer.SSLOptions.OpenSSL_Options.APIVersion := oslAPI_1_0;
        end;
      1:
        begin
          WSServer.SSLOptions.IOHandler := iohOpenSSL;
          WSServer.SSLOptions.OpenSSL_Options.APIVersion := oslAPI_1_1;
        end;
      2:
        begin
          WSServer.SSLOptions.IOHandler := iohOpenSSL;
          WSServer.SSLOptions.OpenSSL_Options.APIVersion := oslAPI_3_0;
        end;
      3:
        WSServer.SSLOptions.IOHandler := iohSChannel;
    end;
    if cboOpenSSLAPI.ItemIndex = 3 then
    begin
      WSServer.SSLOptions.CertFile := 'sgc_schannel.pfx';
      WSServer.SSLOptions.KeyFile := '';
      WSServer.SSLOptions.RootCertFile := '';
      WSServer.SSLOptions.Password := '1234';
    end
    else
    begin
      WSServer.SSLOptions.CertFile := 'sgc.pem';
      WSServer.SSLOptions.KeyFile := 'sgc.pem';
      WSServer.SSLOptions.RootCertFile := 'sgc.pem';
      WSServer.SSLOptions.Password := '';
    end;
    case cboTLSVersion.ItemIndex of
      0:
        WSServer.SSLOptions.Version := tlsUndefined;
      1:
        WSServer.SSLOptions.Version := tls1_0;
      2:
        WSServer.SSLOptions.Version := tls1_1;
      3:
        WSServer.SSLOptions.Version := tls1_2;
      4:
        WSServer.SSLOptions.Version := tls1_3;
    end;
  end;

  WSServer.SSLOptions.OpenSSL_Options.ECDHE := chkECDHE.Checked;
  WSServer.SSL := chkSSL.Checked;

  if chkSSL.Checked then
  begin
    With WSServer.Bindings.Add do
    begin
      Port := StrToInt(txtSSLPort.Text);
      IP := txtHost.Text;
    end;
    WSServer.SSLOptions.Port := StrToInt(txtSSLPort.Text);
  end;

  // ... active
  WSServer.Active := True;
  if WSServer.Active then
  begin
    memoLog.Lines.Add('#Server Started: ' + txtHost.Text + ':' +
      IntToStr(WSServer.Port));
    if chkSSE.Checked then
      memoLog.Lines.Add('#SSE FallBack Enabled');
    if chkSSL.Checked then
    begin
      if cboOpenSSLAPI.ItemIndex = 3 then
        memoLog.Lines.Add('#SSL Enabled (SChannel)')
      else
        memoLog.Lines.Add('#SSL Enabled (OpenSSL)');
    end;
    if chkHTTP2.Checked then
      memoLog.Lines.Add('#HTTP/2 Enabled');
    if chkHTTP3.Checked then
      memoLog.Lines.Add('#HTTP/3 Enabled');
    if chkCompressed.Checked then
      memoLog.Lines.Add('#Compression Enabled');
    if chkAuthentication.Checked then
      memoLog.Lines.Add('#Authentication Enabled');
    pnlServerOptions.Enabled := False;
    pnlBrowsers.Enabled := True;
  end;
end;

procedure TfrmServerChat.btnStopClick(Sender: TObject);
begin
  WSServer.Active := False;
  WSServer.Bindings.Clear;

  if not WSServer.Active then
  begin
    memoLog.Lines.Add('#Server Stopped');
    pnlServerOptions.Enabled := True;
    pnlBrowsers.Enabled := False;
  end;

  if WSServer.SSLOptions.IOHandler <> iohSChannel then
    UnLoadOpenSSLLibrary;
end;

procedure TfrmServerChat.chkAuthenticationClick(Sender: TObject);
begin
  WSServer.Authentication.Enabled := chkAuthentication.Checked;
end;

procedure TfrmServerChat.chkCompressedClick(Sender: TObject);
begin
  WSServer.Extensions.PerMessage_Deflate.Enabled := chkCompressed.Checked;
end;

procedure TfrmServerChat.chkSSEClick(Sender: TObject);
begin
  WSServer.FallBack.ServerSentEvents.Enabled := chkSSE.Checked;
end;

procedure TfrmServerChat.WSServerAuthentication(Connection: TsgcWSConnection;
  aUser, aPassword: string; var Authenticated: Boolean);
begin
  memoLog.Lines.Add('#Authentication: ' + aUser + ':' + aPassword);
end;

procedure TfrmServerChat.WSServerCommandGet(AContext: TIdContext;
  ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo);
begin
  if ARequestInfo.Document = '/jquery.mobile.css' then
  begin
    AResponseInfo.ContentText := pageJQueryMobileCSS.Content;
    AResponseInfo.ContentType := 'text/css';
    AResponseInfo.ResponseNo := 200;
  end
  else if ARequestInfo.Document = '/jquery.js' then
  begin
    AResponseInfo.ContentText := pageJQuery.Content;
    AResponseInfo.ContentType := 'text/javascript';
    AResponseInfo.ResponseNo := 200;
  end
  else if ARequestInfo.Document = '/jquery.mobile.js' then
  begin
    AResponseInfo.ContentText := pageJQueryMobile.Content;
    AResponseInfo.ContentType := 'text/javascript';
    AResponseInfo.ResponseNo := 200;
  end
  else
  begin
    FRequestSSL := chkSSL.Checked;
    AResponseInfo.ContentText := pageChat.Content;
    AResponseInfo.ContentType := 'text/html';
    AResponseInfo.ResponseNo := 200;
  end;
end;

procedure TfrmServerChat.WSServerConnect(Connection: TsgcWSConnection);
begin
  memoLog.Lines.Add('Connected: ' + Connection.IP);
end;

procedure TfrmServerChat.WSServerDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  memoLog.Lines.Add('Disconnected (' + IntToStr(Code) + '): ' + Connection.IP);
end;

procedure TfrmServerChat.WSServerError(Connection: TsgcWSConnection;
  const Error: string);
begin
  memoLog.Lines.Add('Error: ' + Connection.IP + ' - ' + Error);
end;

procedure TfrmServerChat.WSServerException(Connection: TsgcWSConnection;
  E: Exception);
begin
  if Assigned(Connection) then
    memoLog.Lines.Add('Exception: ' + Connection.IP + ' - ' + E.Message)
  else
    memoLog.Lines.Add('Exception: ' + E.Message);
end;

procedure TfrmServerChat.WSServerMessage(Connection: TsgcWSConnection;
  const Text: string);
begin
  memoLog.Lines.Add(Connection.IP + ':' + Text);
  WSServer.Broadcast(Text);
end;

```

