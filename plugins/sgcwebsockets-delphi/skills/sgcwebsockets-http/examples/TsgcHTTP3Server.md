# TsgcHTTP3Server - Example

Full source of `FHTTP3Server.pas` from the **22.QUIC_Protocol/04.HTTP3_Server** demo, which uses `TsgcHTTP3Server`.

API reference: [TsgcHTTP3Server](../reference/api/TsgcHTTP3Server.md)
Source demo: `22.QUIC_Protocol/04.HTTP3_Server` (file `FHTTP3Server.pas`)

```pascal
{ ***************************************************************************
  sgcWebSocket component

  written by eSeGeCe
  copyright © 2026
  Email : info@esegece.com
  Web : https://www.esegece.com
  *************************************************************************** }

unit FHTTP3Server;

interface

uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls,
  // sgc
  sgcQUIC, sgcHTTP3_Classes, sgcHTTP3_Types,
  sgcQUIC_Server;

type
  TfrmHTTP3Server = class(TForm)
    pnlTop: TPanel;
    lblHost: TLabel;
    edtHost: TEdit;
    lblPort: TLabel;
    edtPort: TEdit;
    btnStart: TButton;
    btnStop: TButton;
    lblCert: TLabel;
    edtCertFile: TEdit;
    lblKey: TLabel;
    edtKeyFile: TEdit;
    lblStatus: TLabel;
    lblConnCount: TLabel;
    pnlBottom: TPanel;
    memoLog: TMemo;
    procedure FormCreate(Sender: TObject);
    procedure FormDestroy(Sender: TObject);
    procedure btnStartClick(Sender: TObject);
    procedure btnStopClick(Sender: TObject);
  private
    FServer: TsgcHTTP3Server;
    procedure DoLog(const aMsg: string);
    procedure OnH3Request(Sender: TObject;
      const aConnection: TsgcQUICServerConnection;
      const aRequest: TsgcHTTP3Request; const aResponse: TsgcHTTP3Response);
    procedure OnH3Connect(Sender: TObject;
      const aConnection: TsgcQUICServerConnection);
    procedure OnH3Disconnect(Sender: TObject;
      const aConnection: TsgcQUICServerConnection; aCode: Int64;
      const aReason: string);
    procedure OnStartup(Sender: TObject);
    procedure OnShutdown(Sender: TObject);
  end;

var
  frmHTTP3Server: TfrmHTTP3Server;

implementation

{$R *.dfm}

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
  DoLog('Generate cert: openssl req -x509 -newkey rsa:2048 -keyout server.key -out server.crt -days 365 -nodes');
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

procedure TfrmHTTP3Server.OnH3Request(Sender: TObject;
  const aConnection: TsgcQUICServerConnection; const aRequest: TsgcHTTP3Request;
  const aResponse: TsgcHTTP3Response);
var
  vBody: string;
begin
  DoLog(CS_H3_METHODS[aRequest.Method] + ' ' + aRequest.Path + ' from ' +
    aConnection.PeerIP);

  // Simple handler: serve HTML for GET /
  if aRequest.Method = h3meGet then
  begin
    vBody := '<!DOCTYPE html><html><head><title>sgcWebSockets HTTP/3 Server</title></head>'
      + '<body><h1>Hello from HTTP/3!</h1>' +
      '<p>Server: sgcWebSockets HTTP/3 Server</p>' + '<p>Path: ' + aRequest.Path
      + '</p>' + '<p>Host: ' + aRequest.Host + '</p>' + '<p>User-Agent: ' +
      aRequest.UserAgent + '</p>' + '</body></html>';
    aResponse.StatusCode := 200;
    aResponse.ContentType := 'text/html; charset=utf-8';
    aResponse.Data := TEncoding.UTF8.GetBytes(vBody);
  end
  else if aRequest.Method = h3mePost then
  begin
    aResponse.StatusCode := 200;
    aResponse.ContentType := 'application/json';
    aResponse.Data := TEncoding.UTF8.GetBytes('{"status":"ok","received":' +
      IntToStr(Length(aRequest.Data)) + '}');
  end
  else
  begin
    aResponse.StatusCode := 405;
    aResponse.ContentType := 'text/plain';
    aResponse.Data := TEncoding.UTF8.GetBytes('Method Not Allowed');
  end;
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

procedure TfrmHTTP3Server.OnStartup(Sender: TObject);
begin
  DoLog('Server started');
  lblStatus.Caption := 'Status: Running';
end;

procedure TfrmHTTP3Server.OnShutdown(Sender: TObject);
begin
  DoLog('Server stopped');
  lblStatus.Caption := 'Status: Stopped';
end;

procedure TfrmHTTP3Server.DoLog(const aMsg: string);
begin
  memoLog.Lines.Add(FormatDateTime('hh:nn:ss.zzz', Now) + ' ' + aMsg);
end;

end.
```

