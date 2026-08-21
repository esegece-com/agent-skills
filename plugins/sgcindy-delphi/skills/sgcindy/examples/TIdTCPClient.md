# TIdTCPClient - Example

Extracted from `fTcpClient.pas` in the **TcpClient** demo: the interface `uses` clause, the `TIdTCPClient` instance declarations and the routines that use them.

API reference: [TIdTCPClient](../reference/api/TIdTCPClient.md)
Source demo: `TcpClient` (file `fTcpClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, IdIOHandler, IdIOHandlerSocket,
  IdIOHandlerStack, IdSSL, IdSSLOpenSSL, IdBaseComponent, IdComponent, IdGlobal,
  IdTCPConnection, IdTCPClient, StdCtrls, IdSSLOpenSSLHeaders,
  IdThreadComponent, IdCTypes;

    IdTCPClient1: TIdTCPClient;

procedure TfrmTCPClient.btnConnectClick(Sender: TObject);
begin
  case cboOpenSSLAPI.ItemIndex of
    0: IdSSLIOHandlerSocketOpenSSL1.SSLOptions.APIVersion := sslvAPI_1_0;
    1: IdSSLIOHandlerSocketOpenSSL1.SSLOptions.APIVersion := sslvAPI_1_1;
    2: IdSSLIOHandlerSocketOpenSSL1.SSLOptions.APIVersion := sslvAPI_3_0;
  end;

  case cboTLSVersion.ItemIndex of
    0,1: IdSSLIOHandlerSocketOpenSSL1.SSLOptions.Method := sslvTLSv1;
    2: IdSSLIOHandlerSocketOpenSSL1.SSLOptions.Method := sslvTLSv1_1;
    3: IdSSLIOHandlerSocketOpenSSL1.SSLOptions.Method := sslvTLSv1_2;
    4: IdSSLIOHandlerSocketOpenSSL1.SSLOptions.Method := sslvTLSv1_3;
  end;

  IdTCPClient1.Host := txtHost.Text;
  IdTCPClient1.Port := StrToInt(txtPort.Text);
  IdSSLIOHandlerSocketOpenSSL1.PassThrough := False;

  IdTCPClient1.Connect;
end;

procedure TfrmTCPClient.btnDisconnectClick(Sender: TObject);
begin
  IdTCPClient1.Disconnect;
end;

procedure TfrmTCPClient.btnSendClick(Sender: TObject);
begin
  IdTCPClient1.IOHandler.WriteBufferOpen;
  Try
    IdTCPClient1.IOHandler.Write(ToBytes(txtMessage.Text));
    txtMessage.Text := '';
    IdTCPClient1.IOHandler.WriteBufferFlush;
  Finally
    IdTCPClient1.IOHandler.WriteBufferClose;
  End;
end;

procedure TfrmTCPClient.IdTCPClient1Connected(Sender: TObject);
begin
  DoLog('#connected');

  IdThreadComponent1.Active := True;
end;

procedure TfrmTCPClient.IdTCPClient1Disconnected(Sender: TObject);
begin
  DoLog('#disconnected');
  IdThreadComponent1.Stop;
end;

procedure TfrmTCPClient.IdThreadComponent1Run(Sender: TIdThreadComponent);
var
    vText : string;
begin
  // ... read message from server
  Try
    vText := IdTCPClient1.IOHandler.ReadLn();

    // ... messages log
    DoLog('#received: ' + vText);
  Except
    // nothing
  End;
end;

```

