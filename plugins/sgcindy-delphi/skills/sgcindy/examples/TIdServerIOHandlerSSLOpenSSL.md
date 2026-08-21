# TIdServerIOHandlerSSLOpenSSL - Example

Extracted from `fTcpServer.pas` in the **TcpServer** demo: the interface `uses` clause, the `TIdServerIOHandlerSSLOpenSSL` instance declarations and the routines that use them.

API reference: [TIdServerIOHandlerSSLOpenSSL](../reference/api/TIdServerIOHandlerSSLOpenSSL.md)
Source demo: `TcpServer` (file `fTcpServer.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, IdIOHandler, IdIOHandlerSocket,
  IdIOHandlerStack, IdSSL, IdSSLOpenSSL, IdBaseComponent, IdComponent, IdGlobal,
  IdTCPConnection, IdTCPServer, StdCtrls, IdSSLOpenSSLHeaders,
  IdContext, IdServerIOHandler, IdCustomTCPServer;

    IdServerIOHandlerSSLOpenSSL1: TIdServerIOHandlerSSLOpenSSL;

procedure TfrmTCPServer.btnStartClick(Sender: TObject);
begin
  case cboOpenSSLAPI.ItemIndex of
    0: IdServerIOHandlerSSLOpenSSL1.SSLOptions.APIVersion := sslvAPI_1_0;
    1: IdServerIOHandlerSSLOpenSSL1.SSLOptions.APIVersion := sslvAPI_1_1;
    2: IdServerIOHandlerSSLOpenSSL1.SSLOptions.APIVersion := sslvAPI_3_0;
  end;

  case cboTLSVersion.ItemIndex of
    0,1: IdServerIOHandlerSSLOpenSSL1.SSLOptions.Method := sslvTLSv1;
    2: IdServerIOHandlerSSLOpenSSL1.SSLOptions.Method := sslvTLSv1_1;
    3: IdServerIOHandlerSSLOpenSSL1.SSLOptions.Method := sslvTLSv1_2;
    4: IdServerIOHandlerSSLOpenSSL1.SSLOptions.Method := sslvTLSv1_3;
  end;

  IdServerIOHandlerSSLOpenSSL1.SSLOptions.Mode := sslmServer;
  IdServerIOHandlerSSLOpenSSL1.SSLOptions.VerifyDepth := 0;
  IdServerIOHandlerSSLOpenSSL1.SSLOptions.CertFile := txtCertificate.Text;
  IdServerIOHandlerSSLOpenSSL1.SSLOptions.KeyFile := txtKey.Text;

  IdTCPServer1.DefaultPort := StrToInt(txtPort.Text);

  IdTCPServer1.Active := True;

  DoLog('#started');
end;

procedure TfrmTCPServer.IdServerIOHandlerSSLOpenSSL1StatusInfoEx(ASender:
    TObject; const AsslSocket: PSSL; const AWhere, Aret: Integer; const AType,
    AMsg: string);
begin
  DoLog('status: ' + AMsg);
end;

```

