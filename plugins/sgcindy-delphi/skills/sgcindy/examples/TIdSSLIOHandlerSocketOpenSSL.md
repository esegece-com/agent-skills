# TIdSSLIOHandlerSocketOpenSSL - Example

Extracted from `fFtpClient.pas` in the **FtpClient** demo: the interface `uses` clause, the `TIdSSLIOHandlerSocketOpenSSL` instance declarations and the routines that use them.

API reference: [TIdSSLIOHandlerSocketOpenSSL](../reference/api/TIdSSLIOHandlerSocketOpenSSL.md)
Source demo: `FtpClient` (file `fFtpClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, IdIOHandler, IdIOHandlerSocket,
  IdIOHandlerStack, IdSSL, IdSSLOpenSSL, IdBaseComponent, IdComponent, IdGlobal,
  StdCtrls, IdSSLOpenSSLHeaders, IdTCPClient, IdExplicitTLSClientServerBase,
  IdFTP, IdTCPConnection, IdFTPCommon;

    IdSSLIOHandlerSocketOpenSSL1: TIdSSLIOHandlerSocketOpenSSL;

procedure TfrmftpClient.btnConnectClick(Sender: TObject);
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

  IdFTP1.Host := txtHost.Text;
  IdFTP1.Port := StrToInt(txtPort.Text);
  IdSSLIOHandlerSocketOpenSSL1.PassThrough := False;

  IdFTP1.Username := txtUser.Text;
  IdFTP1.Password := txtPassword.Text;

  IdFTP1.UseTLS := utUseExplicitTLS;
  IdFTP1.DataPortProtection := ftpdpsPrivate;
  IdFTP1.TransferType := ftBinary;
  IdFTP1.Passive := True;

  IdFTP1.Connect;
end;

procedure TfrmftpClient.IdSSLIOHandlerSocketOpenSSL1StatusInfoEx(ASender: TObject;
    const AsslSocket: PSSL; const AWhere, Aret: Integer; const AType, AMsg:
    string);
begin
  DoLog(AMsg);
end;

```

