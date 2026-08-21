# TsgcWSPClient_WAMP - Example

Extracted from `uClientWAMP.pas` in the **02.WebSocket_Protocols/04.WAMP_Protocol** demo: the interface `uses` clause, the `TsgcWSPClient_WAMP` instance declarations and the routines that use them.

API reference: [TsgcWSPClient_WAMP](../reference/api/TsgcWSPClient_WAMP.md)
Source demo: `02.WebSocket_Protocols/04.WAMP_Protocol` (file `uClientWAMP.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, sgcWebSocket_Classes, sgcWebSocket_Client, sgcWebSocket, StdCtrls,
  ExtCtrls, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocol_WAMP_Client, sgcWebSocket_Protocols, sgcBase_Classes,
  sgcTCP_Classes, sgcWebSocket_Classes_Indy;

    WSPWAMP: TsgcWSPClient_WAMP;

procedure TfrmClientWAMP.btnPrefixClick(Sender: TObject);
begin
  WSPWAMP.Prefix(txtKey.Text, txtValue.Text);
end;

procedure TfrmClientWAMP.btnSubscribeClick(Sender: TObject);
begin
  WSPWAMP.Subscribe(txtTopicURI.text);
end;

procedure TfrmClientWAMP.btnUnsubscribeClick(Sender: TObject);
begin
  WSPWAMP.UnSubscribe(txtTopicURI.Text);
end;

procedure TfrmClientWAMP.btnCallClick(Sender: TObject);
begin
  WSPWAMP.Call(txtCallId.Text, txtProcURI.Text, txtArguments.Text);
end;

procedure TfrmClientWAMP.btnCancelCallClick(Sender: TObject);
begin
  WSPWAMP.CancelCall(txtProgressCallId.Text);
end;

procedure TfrmClientWAMP.btnPublishClick(Sender: TObject);
begin
  WSPWAMP.Publish(txtTopic.Text, txtEvent.Text);
end;

procedure TfrmClientWAMP.btnProgressCallClick(Sender: TObject);
begin
  WSPWAMP.Call(txtProgressCallId.Text, txtProgressProcURI.Text, txtProgressArguments.Text);
end;

procedure TfrmClientWAMP.WSPWAMPCallError(Connection:
    TsgcWSConnection; CallId, ErrorURI, ErrorDesc, ErrorDetails: string);
begin
  memoLog.Lines.Add('#Call Error: ' + CallId + ' - ' + ErrorURI + ' - ' + ErrorDesc + ' - ' + ErrorDetails);
end;

procedure TfrmClientWAMP.WSPWAMPCallResult(Connection:
    TsgcWSConnection; CallId, Result: string);
begin
  memoLog.Lines.Add('#Call Result: ' + CallId + ' - ' + Result);
end;

procedure TfrmClientWAMP.WSPWAMPConnect(Connection:
    TsgcWSConnection);
begin
  memoLog.Lines.Add('#connected');
  chkTLS.Enabled := False;
  chkCompressed.Enabled := False;
end;

procedure TfrmClientWAMP.WSPWAMPDisconnect(Connection:
    TsgcWSConnection; Code: Integer);
begin
  memoLog.Lines.Add('#disconnected (' + IntToStr(Code) + ')');
  chkTLS.Enabled := True;
  chkCompressed.Enabled := True;
end;

procedure TfrmClientWAMP.WSPWAMPError(Connection: TsgcWSConnection;
    const Error: string);
begin
  memoLog.Lines.Add('#error: ' + Error);
end;

procedure TfrmClientWAMP.WSPWAMPEvent(Connection: TsgcWSConnection;
    TopicURI, Event: string);
begin
  memoLog.Lines.Add('#Event: ' + TopicURI + ' - ' + Event);
end;

procedure TfrmClientWAMP.WSPWAMPMessage(Connection:
    TsgcWSConnection; const Text: string);
begin
  memoLog.Lines.Add(Text);
end;

procedure TfrmClientWAMP.WSPWAMPWelcome(Connection:
    TsgcWSConnection; SessionId, ProtocolVersion, ServerIdent: string);
begin
  memoLog.Lines.Add('#Welcome: ' + SessionId + ' - ' + ProtocolVersion + ' - ' + ServerIdent);
end;

procedure TfrmClientWAMP.WSPWAMPCallProgressResult(Connection:
    TsgcWSConnection; CallId, Result: string);
begin
  memoLog.Lines.Add('#Call Progress Result: ' + CallId + ' - ' + Result);
end;

```

