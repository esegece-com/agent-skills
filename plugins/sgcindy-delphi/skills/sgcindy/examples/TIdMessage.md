# TIdMessage - Example

Extracted from `fIMAP4Client.pas` in the **IMAP4Client** demo: the interface `uses` clause, the `TIdMessage` instance declarations and the routines that use them.

API reference: [TIdMessage](../reference/api/TIdMessage.md)
Source demo: `IMAP4Client` (file `fIMAP4Client.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls, IdIOHandler, IdIOHandlerSocket,
  IdIOHandlerStack, IdSSL, IdSSLOpenSSL, IdSSLOpenSSLHeaders,
  IdBaseComponent, IdComponent, IdTCPConnection, IdTCPClient,
  IdExplicitTLSClientServerBase, IdIMAP4, IdMessage;

  oMsg: TIdMessage;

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

