# TsgcWSPClient_sgc - Example

Extracted from `uClientPROTOCOL.pas` in the **02.WebSocket_Protocols/01.SGC_Generic_PubSub_Protocol** demo: the interface `uses` clause, the `TsgcWSPClient_sgc` instance declarations and the routines that use them.

API reference: [TsgcWSPClient_sgc](../reference/api/TsgcWSPClient_sgc.md)
Source demo: `02.WebSocket_Protocols/01.SGC_Generic_PubSub_Protocol` (file `uClientPROTOCOL.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, sgcWebSocket_Classes, sgcWebSocket_Client, sgcWebSocket, StdCtrls,
  ExtCtrls, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocol_WAMP_Client, sgcWebSocket_Protocols,
  sgcWebSocket_Protocol_sgc_Client, sgcWebSocket_Classes_Indy,
  sgcWebSocket_Types, sgcBase_Classes, sgcSocket_Classes, sgcTCP_Classes;

    WSPPROTOCOL: TsgcWSPClient_sgc;

procedure TfrmClientPROTOCOL.btnCommitClick(Sender: TObject);
begin
  WSPPROTOCOL.Commit(txtTransactionChannel.Text);
end;

procedure TfrmClientPROTOCOL.btnGetSessionClick(Sender: TObject);
begin
  WSPProtocol.GetSession;
end;

procedure TfrmClientPROTOCOL.btnNotifyClick(Sender: TObject);
begin
  WSPProtocol.Notify(txtNotify.Text);
end;

procedure TfrmClientPROTOCOL.btnSubscribeClick(Sender: TObject);
begin
  WSPPROTOCOL.Subscribe(txtChannel.text);
end;

procedure TfrmClientPROTOCOL.btnStartClick(Sender: TObject);
begin
  case cboQoSLevel.ItemIndex of
    0: WSPPROTOCOL.QoS.Level := qosLevel0;
    1: WSPPROTOCOL.QoS.Level := qosLevel1;
    2: WSPPROTOCOL.QoS.Level := qosLevel2;
  end;

  WSClient.Port := StrToInt(txtDefaultPort.Text);
  WSClient.Host := txtHost.Text;

  WSClient.TLS := chkTLS.Checked;

  WSClient.Proxy.Enabled := chkProxy.Checked;
  WSClient.Proxy.Username := txtProxyUsername.Text;
  WSClient.Proxy.Password := txtProxyPassword.Text;
  WSClient.Proxy.Host := txtProxyHost.Text;
  if txtProxyPort.Text <> '' then
    WSClient.Proxy.Port := StrToInt(txtProxyPort.Text);

  WSClient.Extensions.DeflateFrame.Enabled := chkCompressed.Checked;

  // ... active
  WSClient.Active := True;
  if WSClient.Active then
    pnlClientOptions.Enabled := False;
end;

procedure TfrmClientPROTOCOL.btnUnsubscribeClick(Sender: TObject);
begin
  WSPPROTOCOL.UnSubscribe(txtChannel.text);
end;

procedure TfrmClientPROTOCOL.btnRPCClick(Sender: TObject);
begin
  WSPPROTOCOL.RPC(txtRPCID.Text, txtRPCMethod.Text, txtRPCParams.Text);
end;

procedure TfrmClientPROTOCOL.btnPublishClick(Sender: TObject);
begin
  WSPPROTOCOL.Publish(txtPublishMessage.Text, txtPublishChannel.Text, '', TwsQueue(cboQueueLevel.ItemIndex));
end;

procedure TfrmClientPROTOCOL.btnRollBackClick(Sender: TObject);
begin
  WSPPROTOCOL.RollBack(txtTransactionChannel.Text);
end;

procedure TfrmClientPROTOCOL.btnStartTransactionClick(Sender: TObject);
begin
  WSPPROTOCOL.StartTransaction(txtTransactionChannel.Text);
end;

procedure TfrmClientPROTOCOL.btnUnSubscribeAllClick(Sender: TObject);
begin
  WSPPROTOCOL.UnSubscribeAll;
end;

procedure TfrmClientPROTOCOL.WSPPROTOCOLConnect(Connection:
    TsgcWSConnection);
begin
  memoLog.Lines.Add('#connected');
  chkTLS.Enabled := False;
  chkCompressed.Enabled := False;
end;

procedure TfrmClientPROTOCOL.WSPPROTOCOLDisconnect(Connection:
    TsgcWSConnection; Code: Integer);
begin
  memoLog.Lines.Add('#disconnected (' + IntToStr(Code) + ')');
  chkTLS.Enabled := True;
  chkCompressed.Enabled := True;
end;

procedure TfrmClientPROTOCOL.WSPPROTOCOLError(Connection: TsgcWSConnection;
    const Error: string);
begin
  memoLog.Lines.Add('#error: ' + Error);
end;

procedure TfrmClientPROTOCOL.WSPPROTOCOLMessage(Connection:
    TsgcWSConnection; const Text: string);
begin
  memoLog.Lines.Add(Text);
end;

procedure TfrmClientPROTOCOL.WSPPROTOCOLAcknowledgment(Connection:
    TsgcWSConnection; const Id: string);
begin
  memoLog.Lines.Add('#acknowledgment: ' + Id);
end;

procedure TfrmClientPROTOCOL.WSPPROTOCOLEvent(Connection: TsgcWSConnection;
    const Channel, Text: string);
begin
  memoLog.Lines.Add('#Event: ' + Channel + ' - ' + Text);
end;

procedure TfrmClientPROTOCOL.WSPPROTOCOLRPCError(Connection: TsgcWSConnection;
    Id: string; ErrorCode: Integer; ErrorMessage, ErrorData: string);
begin
  memoLog.Lines.Add('#RPC Error: ' + Id + ' - ' + IntToStr(ErrorCode) + ' - ' + ErrorMessage + ' - ' + ErrorData);
end;

procedure TfrmClientPROTOCOL.WSPPROTOCOLRPCResult(Connection: TsgcWSConnection;
    Id, Result: string);
begin
  memoLog.Lines.Add('#RPC Result: ' + Id + ' - ' + Result);
end;

procedure TfrmClientPROTOCOL.WSPPROTOCOLSession(Connection: TsgcWSConnection;
    Guid: string);
begin
  memoLog.Lines.Add('#session: ' + Guid);
end;

procedure TfrmClientPROTOCOL.WSPPROTOCOLSubscription(Connection:
    TsgcWSConnection; const Subscription: string);
begin
  memoLog.Lines.Add('#subscribed: ' + Subscription);
end;

procedure TfrmClientPROTOCOL.WSPPROTOCOLUnSubscription(Connection:
    TsgcWSConnection; const Subscription: string);
begin
  memoLog.Lines.Add('#unsubscribed: ' + Subscription);
end;

```

