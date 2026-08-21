# TIdTCPServer - Example

Extracted from `fTcpServer.pas` in the **TcpServer** demo: the interface `uses` clause, the `TIdTCPServer` instance declarations and the routines that use them.

API reference: [TIdTCPServer](../reference/api/TIdTCPServer.md)
Source demo: `TcpServer` (file `fTcpServer.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, IdIOHandler, IdIOHandlerSocket,
  IdIOHandlerStack, IdSSL, IdSSLOpenSSL, IdBaseComponent, IdComponent, IdGlobal,
  IdTCPConnection, IdTCPServer, StdCtrls, IdSSLOpenSSLHeaders,
  IdContext, IdServerIOHandler, IdCustomTCPServer;

    IdTCPServer1: TIdTCPServer;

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

procedure TfrmTCPServer.btnStopClick(Sender: TObject);
begin
  IdTCPServer1.Active := False;

  DoLog('#stopped');
end;

procedure TfrmTCPServer.IdTCPServer1Connect(AContext: TIdContext);
begin
  DoLog('#connected');
  TIdSSLIOHandlerSocketBase(AContext.Connection.IOHandler).PassThrough := false;
end;

procedure TfrmTCPServer.IdTCPServer1Disconnect(AContext: TIdContext);
begin
  DoLog('#disconnected');
end;

procedure TfrmTCPServer.IdTCPServer1Exception(AContext: TIdContext; AException:
    Exception);
begin
  DoLog('#exception: ' + AException.message);
end;

procedure TfrmTCPServer.IdTCPServer1Execute(AContext: TIdContext);
var
  vMessage: string;
begin

  if AContext.Connection.IOHandler.InputBufferIsEmpty then
    AContext.Connection.IOHandler.CheckForDataOnSource(10)
  else
  begin
    vMessage := AContext.Connection.IOHandler.InputBuffer.AsString;
    AContext.Connection.IOHandler.InputBuffer.Clear;
    DoLog('#received: ' + vMessage);
    AContext.Connection.IOHandler.WriteLn(vMessage)
  end;
end;

procedure TfrmTCPServer.IdTCPServer1Status(ASender: TObject; const AStatus:
    TIdStatus; const AStatusText: string);
begin
  DoLog(AStatusText);
end;

```

