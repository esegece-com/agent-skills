# TsgcHTTP3Server - Example

Extracted from `FHTTP3Server.pas` in the **22.QUIC_Protocol/04.HTTP3_Server** demo: the interface `uses` clause, the `TsgcHTTP3Server` instance declarations and the routines that use them.

API reference: [TsgcHTTP3Server](../reference/api/TsgcHTTP3Server.md)
Source demo: `22.QUIC_Protocol/04.HTTP3_Server` (file `FHTTP3Server.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls,
  // sgc
  sgcQUIC, sgcHTTP3_Classes, sgcHTTP3_Types,
  sgcQUIC_Server, sgcWebSocket_Types;

    FServer: TsgcHTTP3Server;

procedure TfrmHTTP3Server.FormCreate(Sender: TObject);
begin
  FServer := TsgcHTTP3Server.Create(nil);
  FServer.OnH3Request := OnH3Request;
  FServer.OnH3Connect := OnH3Connect;
  FServer.OnH3Disconnect := OnH3Disconnect;
  FServer.OnStartup := OnStartup;
  FServer.OnShutdown := OnShutdown;

  edtHost.Text := '0.0.0.0';
  edtPort.Text := '4433';
  edtCertFile.Text := 'server.crt';
  edtKeyFile.Text := 'server.key';

  DoLog('HTTP/3 Server Ready');
  DoLog('Generate cert: openssl req -x509 -newkey rsa:2048 -nodes -days 825' +
    ' -keyout server.key -out server.crt' +
    ' -subj "/CN=localhost"' +
    ' -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"');
end;

procedure TfrmHTTP3Server.FormDestroy(Sender: TObject);
begin
  FServer.Free;
end;

procedure TfrmHTTP3Server.btnStartClick(Sender: TObject);
begin
  FServer.Host := edtHost.Text;
  FServer.Port := StrToInt(edtPort.Text);
  FServer.QUICOptions.SSLOptions.CertFile := edtCertFile.Text;
  FServer.QUICOptions.SSLOptions.KeyFile := edtKeyFile.Text;
  FServer.QUICOptions.SSLOptions.VerifyCertificate := False;
  FServer.QUICOptions.SSLOptions.IOHandler := iohNativeTLS;

  DoLog('Starting on ' + edtHost.Text + ':' + edtPort.Text + '...');
  try
    FServer.Start;
  except
    on E: Exception do
    begin
      DoLog('Error: ' + E.Message);
      lblStatus.Caption := 'Status: Error';
    end;
  end;
end;

procedure TfrmHTTP3Server.btnStopClick(Sender: TObject);
begin
  FServer.Stop;
end;

procedure TfrmHTTP3Server.OnH3Connect(Sender: TObject;
  const aConnection: TsgcQUICServerConnection);
begin
  DoLog('Client connected: ' + aConnection.PeerIP + ':' +
    IntToStr(aConnection.PeerPort));
  lblConnCount.Caption := 'Connections: ' + IntToStr(FServer.ConnectionCount);
end;

procedure TfrmHTTP3Server.OnH3Disconnect(Sender: TObject;
  const aConnection: TsgcQUICServerConnection; aCode: Int64;
  const aReason: string);
begin
  DoLog('Client disconnected: ' + aConnection.PeerIP);
  lblConnCount.Caption := 'Connections: ' +
    IntToStr(FServer.ConnectionCount - 1);
end;

```

