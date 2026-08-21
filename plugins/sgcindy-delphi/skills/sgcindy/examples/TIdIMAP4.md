# TIdIMAP4 - Example

Extracted from `fIMAP4Client.pas` in the **IMAP4Client** demo: the interface `uses` clause, the `TIdIMAP4` instance declarations and the routines that use them.

API reference: [TIdIMAP4](../reference/api/TIdIMAP4.md)
Source demo: `IMAP4Client` (file `fIMAP4Client.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls, IdIOHandler, IdIOHandlerSocket,
  IdIOHandlerStack, IdSSL, IdSSLOpenSSL, IdSSLOpenSSLHeaders,
  IdBaseComponent, IdComponent, IdTCPConnection, IdTCPClient,
  IdExplicitTLSClientServerBase, IdIMAP4, IdMessage;

    FIMAP4: TIdIMAP4;

procedure TfrmIMAP4Client.FormCreate(Sender: TObject);
begin
  FSSLHandler := TIdSSLIOHandlerSocketOpenSSL.Create(nil);
  FIMAP4 := TIdIMAP4.Create(nil);
  FIMAP4.IOHandler := FSSLHandler;
end;

procedure TfrmIMAP4Client.FormDestroy(Sender: TObject);
begin
  if FIMAP4.Connected then
    FIMAP4.Disconnect;
  FreeAndNil(FIMAP4);
  FreeAndNil(FSSLHandler);
end;

procedure TfrmIMAP4Client.btnConnectClick(Sender: TObject);
begin
  try
    FIMAP4.Host := txtHost.Text;
    FIMAP4.Port := StrToIntDef(txtPort.Text, 143);
    FIMAP4.Username := txtUsername.Text;
    FIMAP4.Password := txtPassword.Text;

    case cboOpenSSLAPI.ItemIndex of
      0:
        FSSLHandler.SSLOptions.SSLVersions :=
          [sslvTLSv1, sslvTLSv1_1, sslvTLSv1_2];
      1:
        FSSLHandler.SSLOptions.SSLVersions := [sslvTLSv1_2];
    end;

    case cboTLSVersion.ItemIndex of
      0:
        FIMAP4.UseTLS := utNoTLSSupport;
      1:
        FIMAP4.UseTLS := utUseExplicitTLS;
      2:
        FIMAP4.UseTLS := utUseImplicitTLS;
    else
      FIMAP4.UseTLS := utUseExplicitTLS;
    end;

    FIMAP4.Connect;
    DoLog('Connected to ' + FIMAP4.Host + ':' + IntToStr(FIMAP4.Port));
  except
    on E: Exception do
      DoLog('Connect error: ' + E.Message);
  end;
end;

procedure TfrmIMAP4Client.btnDisconnectClick(Sender: TObject);
begin
  try
    FIMAP4.Disconnect;
    DoLog('Disconnected.');
  except
    on E: Exception do
      DoLog('Disconnect error: ' + E.Message);
  end;
end;

procedure TfrmIMAP4Client.btnListMailboxesClick(Sender: TObject);
var
  oList: TStringList;
  i: Integer;
begin
  oList := TStringList.Create;
  try
    try
      FIMAP4.ListMailBoxes(oList);
      DoLog('--- Mailboxes ---');
      for i := 0 to oList.Count - 1 do
        DoLog('  ' + oList[i]);
      DoLog('Total: ' + IntToStr(oList.Count) + ' mailbox(es)');
    except
      on E: Exception do
        DoLog('ListMailboxes error: ' + E.Message);
    end;
  finally
    oList.Free;
  end;
end;

procedure TfrmIMAP4Client.btnSelectMailboxClick(Sender: TObject);
begin
  try
    FIMAP4.SelectMailBox(txtMailbox.Text);
    DoLog('Selected mailbox: ' + txtMailbox.Text + ' (' +
      IntToStr(FIMAP4.MailBox.TotalMsgs) + ' messages)');
  except
    on E: Exception do
      DoLog('SelectMailbox error: ' + E.Message);
  end;
end;

procedure TfrmIMAP4Client.btnFetchMessageClick(Sender: TObject);
var
  oMsg: TIdMessage;
  vMsgNum: Integer;
begin
  vMsgNum := StrToIntDef(txtMsgNum.Text, 0);
  if vMsgNum <= 0 then
  begin
    DoLog('Invalid message number.');
    Exit;
  end;

  oMsg := TIdMessage.Create(nil);
  try
    try
      FIMAP4.Retrieve(vMsgNum, oMsg);
      DoLog('--- Message #' + IntToStr(vMsgNum) + ' ---');
      DoLog('  Subject: ' + oMsg.Subject);
      DoLog('  From: ' + oMsg.From.Text);
      DoLog('  Date: ' + DateTimeToStr(oMsg.Date));
    except
      on E: Exception do
        DoLog('FetchMessage error: ' + E.Message);
    end;
  finally
    oMsg.Free;
  end;
end;

```

