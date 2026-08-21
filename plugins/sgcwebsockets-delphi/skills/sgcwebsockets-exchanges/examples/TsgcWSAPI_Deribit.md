# TsgcWSAPI_Deribit - Example

Extracted from `uDeribit.pas` in the **05.Crypto/18.Deribit** demo: the interface `uses` clause, the `TsgcWSAPI_Deribit` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Deribit](../reference/api/TsgcWSAPI_Deribit.md)
Source demo: `05.Crypto/18.Deribit` (file `uDeribit.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_Deribit, sgcHTTP_API_Deribit;

    Deribit: TsgcWSAPI_Deribit;

procedure TfrmWebSocketClient.FormCreate(Sender: TObject);
begin
  Deribit.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
end;

procedure TfrmWebSocketClient.btnDeribitSubscribeTickerClick(Sender: TObject);
begin
  Deribit.SubscribeTicker(txtDeribitInstrument.Text);
end;

procedure TfrmWebSocketClient.btnDeribitUnSubscribeTickerClick(Sender: TObject);
begin
  Deribit.UnSubscribeTicker(txtDeribitInstrument.Text);
end;

procedure TfrmWebSocketClient.btnDeribitSubscribeTradesClick(Sender: TObject);
begin
  Deribit.SubscribeTrades(txtDeribitInstrument.Text);
end;

procedure TfrmWebSocketClient.btnDeribitUnSubscribeTradesClick(Sender: TObject);
begin
  Deribit.UnSubscribeTrades(txtDeribitInstrument.Text);
end;

procedure TfrmWebSocketClient.btnDeribitSubscribeOrderBookClick(Sender: TObject);
begin
  Deribit.SubscribeOrderBook(txtDeribitInstrument.Text);
end;

procedure TfrmWebSocketClient.btnDeribitUnSubscribeOrderBookClick
  (Sender: TObject);
begin
  Deribit.UnSubscribeOrderBook(txtDeribitInstrument.Text);
end;

procedure TfrmWebSocketClient.btnDeribitSubscribeCandleClick(Sender: TObject);
begin
  Deribit.SubscribeCandle(txtDeribitInstrument.Text);
end;

procedure TfrmWebSocketClient.btnDeribitUnSubscribeCandleClick(Sender: TObject);
begin
  Deribit.UnSubscribeCandle(txtDeribitInstrument.Text);
end;

procedure TfrmWebSocketClient.btnDeribitSubscribePerpetualClick(Sender: TObject);
begin
  Deribit.SubscribePerpetual(txtDeribitInstrument.Text);
end;

procedure TfrmWebSocketClient.btnDeribitUnSubscribePerpetualClick
  (Sender: TObject);
begin
  Deribit.UnSubscribePerpetual(txtDeribitInstrument.Text);
end;

procedure TfrmWebSocketClient.btnDeribitSubscribeOrdersClick(Sender: TObject);
begin
  Deribit.SubscribeOrders(txtDeribitInstrument.Text);
end;

procedure TfrmWebSocketClient.btnDeribitUnSubscribeOrdersClick(Sender: TObject);
begin
  Deribit.UnSubscribeOrders(txtDeribitInstrument.Text);
end;

procedure TfrmWebSocketClient.btnDeribitSubscribePositionsClick(Sender: TObject);
begin
  Deribit.SubscribePositions('BTC');
end;

procedure TfrmWebSocketClient.btnDeribitUnSubscribePositionsClick
  (Sender: TObject);
begin
  Deribit.UnSubscribePositions('BTC');
end;

procedure TfrmWebSocketClient.btnDeribitPingClick(Sender: TObject);
begin
  Deribit.Ping;
end;

procedure TfrmWebSocketClient.btnDeribitRESTAuthenticateClick(Sender: TObject);
begin
  DoLog(Deribit.REST_API.Authenticate);
end;

procedure TfrmWebSocketClient.btnDeribitRESTGetInstrumentsClick(Sender: TObject);
begin
  DoLog(Deribit.REST_API.GetInstruments('BTC'));
end;

procedure TfrmWebSocketClient.btnDeribitRESTGetTickerClick(Sender: TObject);
begin
  DoLog(Deribit.REST_API.GetTicker(txtDeribitInstrument.Text));
end;

procedure TfrmWebSocketClient.btnDeribitRESTGetOrderBookClick(Sender: TObject);
begin
  DoLog(Deribit.REST_API.GetOrderBook(txtDeribitInstrument.Text));
end;

procedure TfrmWebSocketClient.btnDeribitRESTGetTradesClick(Sender: TObject);
begin
  DoLog(Deribit.REST_API.GetTrades(txtDeribitInstrument.Text));
end;

procedure TfrmWebSocketClient.btnDeribitRESTGetAccountSummaryClick
  (Sender: TObject);
begin
  DoLog(Deribit.REST_API.GetAccountSummary('BTC'));
end;

procedure TfrmWebSocketClient.DeribitConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.DeribitDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.DeribitDeribitAuthentication(Sender: TObject;
  aSuccess: Boolean; const aError, aRawMessage: string);
begin
  if aSuccess then
    DoLog('#Deribit Authenticated')
  else
    DoLog('#Deribit Authenticated error: ' + aError);
end;

procedure TfrmWebSocketClient.DeribitDeribitSubscribe(Sender: TObject;
  const aRequestId: Integer; aSuccess: Boolean;
  const aError, aRawMessage: string);
begin
  if aSuccess then
    DoLog('#Deribit subscribe ok ' + IntToStr(aRequestId))
  else
    DoLog('#Deribit subscribe error ' + aError);
end;

procedure TfrmWebSocketClient.DeribitDeribitUnSubscribe(Sender: TObject;
  const aRequestId: Integer; aSuccess: Boolean;
  const aError, aRawMessage: string);
begin
  if aSuccess then
    DoLog('#Deribit unsubscribe ok ' + IntToStr(aRequestId))
  else
    DoLog('#Deribit unsubscribe error ' + aError);
end;

procedure TfrmWebSocketClient.DeribitDeribitData(Sender: TObject;
  const aData: string);
begin
  DoLog(aData);
end;

procedure TfrmWebSocketClient.DeribitDeribitError(Sender: TObject;
  aErrorCode: Integer; const aErrorMessage, aRawMessage: string);
begin
  DoLog('#Deribit Error: ' + aErrorMessage);
end;

procedure TfrmWebSocketClient.chkDeribitTestNetClick(Sender: TObject);
begin
  Deribit.Deribit.TestNet := chkDeribitTestNet.Checked;

  DoServerDeribit;
end;

procedure TfrmWebSocketClient.DoServerDeribit;
begin
  DoClear;
  Deribit.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := WSClient.Specifications.RFC6455;
end;

procedure TfrmWebSocketClient.txtDeribitClientIdChange(Sender: TObject);
begin
  Deribit.Deribit.ApiKey := txtDeribitClientId.Text;
  DoServerDeribit;
end;

procedure TfrmWebSocketClient.txtDeribitClientSecretChange(Sender: TObject);
begin
  Deribit.Deribit.ApiSecret := txtDeribitClientSecret.Text;
  DoServerDeribit;
end;

procedure TfrmWebSocketClient.DoClear;
begin
  Deribit.Client := nil;
end;

```

