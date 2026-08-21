# TIdFTP - Example

Extracted from `fFtpClient.pas` in the **FtpClient** demo: the interface `uses` clause, the `TIdFTP` instance declarations and the routines that use them.

API reference: [TIdFTP](../reference/api/TIdFTP.md)
Source demo: `FtpClient` (file `fFtpClient.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, IdIOHandler, IdIOHandlerSocket,
  IdIOHandlerStack, IdSSL, IdSSLOpenSSL, IdBaseComponent, IdComponent, IdGlobal,
  StdCtrls, IdSSLOpenSSLHeaders, IdTCPClient, IdExplicitTLSClientServerBase,
  IdFTP, IdTCPConnection, IdFTPCommon;

    IdFTP1: TIdFTP;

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

procedure TfrmftpClient.btnDisconnectClick(Sender: TObject);
begin
  IdFTP1.Disconnect;
end;

procedure TfrmftpClient.btnListClick(Sender: TObject);
var
  oList: TStringList;
begin
  oList := TStringList.Create;
  Try
    IdFTP1.List(oList, '/', False);
    DoLog(oList.Text);
  Finally
    oList.Free;
  End;
end;

procedure TfrmFtpClient.btnUploadClick(Sender: TObject);
var
  oDialog: TOpenDialog;
begin
  oDialog := TOpenDialog.Create(nil);
  Try
    if oDialog.Execute then
      IdFTP1.Put(oDialog.FileName);
  Finally
    oDialog.Free;
  End;
end;

procedure TfrmftpClient.IdFTP1Connected(Sender: TObject);
begin
  DoLog('#connected');
end;

procedure TfrmftpClient.IdFTP1Disconnected(Sender: TObject);
begin
  DoLog('#disconnected');
end;

```

