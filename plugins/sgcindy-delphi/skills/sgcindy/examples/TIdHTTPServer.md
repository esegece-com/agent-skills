# TIdHTTPServer - Example

Extracted from `fHttpServer.pas` in the **HttpServer** demo: the interface `uses` clause, the `TIdHTTPServer` instance declarations and the routines that use them.

API reference: [TIdHTTPServer](../reference/api/TIdHTTPServer.md)
Source demo: `HttpServer` (file `fHttpServer.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls,
  IdBaseComponent, IdComponent, IdCustomTCPServer, IdCustomHTTPServer,
  IdHTTPServer, IdContext, IdIOHandler, IdIOHandlerSocket, IdIOHandlerStack,
  IdSSL, IdSSLOpenSSL, IdSSLOpenSSLHeaders;

    fHttpServer: TIdHTTPServer;

procedure TfrmHttpServer.FormCreate(Sender: TObject);
begin
  fHttpServer := TIdHTTPServer.Create(nil);
  fHttpServer.OnCommandGet := OnCommandGet;
  FSSLHandler := TIdSSLIOHandlerSocketOpenSSL.Create(nil);
end;

procedure TfrmHttpServer.FormDestroy(Sender: TObject);
begin
  fHttpServer.Free;
  FSSLHandler.Free;
end;

procedure TfrmHttpServer.btnStartClick(Sender: TObject);
begin
  fHttpServer.DefaultPort := StrToIntDef(txtPort.Text, 8080);

  if chkTLS.Checked then
  begin
    case cboOpenSSLAPI.ItemIndex of
      0:
        IdSSLOpenSSLHeaders.IdOpenSSLSetLibPath('',
          TIdOpenSSLAPIVersion.OSSlv10);
      1:
        IdSSLOpenSSLHeaders.IdOpenSSLSetLibPath('',
          TIdOpenSSLAPIVersion.OSSlv11);
      2:
        IdSSLOpenSSLHeaders.IdOpenSSLSetLibPath('',
          TIdOpenSSLAPIVersion.OSSlv30);
    end;

    FSSLHandler.SSLOptions.CertFile := txtCertFile.Text;
    FSSLHandler.SSLOptions.KeyFile := txtKeyFile.Text;
    FSSLHandler.SSLOptions.Mode := sslmServer;
    fHttpServer.IOHandler := FSSLHandler;
  end
  else
    fHttpServer.IOHandler := nil;

  fHttpServer.Active := True;
  DoLog('Server started on port ' + txtPort.Text);
end;

procedure TfrmHttpServer.btnStopClick(Sender: TObject);
begin
  fHttpServer.Active := False;
  DoLog('Server stopped');
end;

```

