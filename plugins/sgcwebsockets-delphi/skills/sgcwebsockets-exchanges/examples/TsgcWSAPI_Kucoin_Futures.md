# TsgcWSAPI_Kucoin_Futures - Example

Extracted from `uKucoin.pas` in the **05.Crypto/11.Kucoin** demo: the interface `uses` clause, the `TsgcWSAPI_Kucoin_Futures` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Kucoin_Futures](../reference/api/TsgcWSAPI_Kucoin_Futures.md)
Source demo: `05.Crypto/11.Kucoin` (file `uKucoin.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_Kucoin, sgcHTTP_API_Kucoin;

    KUCOINFUT: TsgcWSAPI_Kucoin_Futures;

procedure TfrmWebSocketClient.btnKucoinFutGetAccountOverviewClick
  (Sender: TObject);
begin
  DoLog(KUCOINFUT.REST_API.GetAccountOverview);
end;

procedure TfrmWebSocketClient.btnKucoinFutGetOpenContractListClick
  (Sender: TObject);
begin
  DoLog(KUCOINFUT.REST_API.GetOpenContractList);
end;

procedure TfrmWebSocketClient.btnKucoinFutGetOrderInfoContractClick
  (Sender: TObject);
begin
  DoLog(KUCOINFUT.REST_API.GetOrderInfoContract(txtKucoinSymbol.Text));
end;

procedure TfrmWebSocketClient.btnKucoinFutGetPartOrderBook20Click
  (Sender: TObject);
begin
  DoLog(KUCOINFUT.REST_API.GetPartOrderBook20(txtKucoinSymbol.Text));
end;

procedure TfrmWebSocketClient.btnKucoinFutGetTickerClick(Sender: TObject);
begin
  DoLog(KUCOINFUT.REST_API.GetTicker(txtKucoinSymbol.Text));
end;

procedure TfrmWebSocketClient.btnKucoinFutGetTradeHistoryClick(Sender: TObject);
begin
  DoLog(KUCOINFUT.REST_API.GetTradeHistory(txtKucoinSymbol.Text));
end;

procedure TfrmWebSocketClient.btnKucoinFutGetTransactionHistoryClick
  (Sender: TObject);
begin
  DoLog(KUCOINFUT.REST_API.GetTransactionHistory);
end;

procedure TfrmWebSocketClient.btnKucoinFutServiceStatusClick(Sender: TObject);
begin
  DoLog(KUCOINFUT.REST_API.GetServiceStatus);
end;

procedure TfrmWebSocketClient.btnKucoinFutSubscribeAccountBalanceClick
  (Sender: TObject);
begin
  KUCOINFUT.SubscribeAccountBalance(True);
end;

procedure TfrmWebSocketClient.btnKucoinFutSubscribeExecutionDataClick
  (Sender: TObject);
begin
  KUCOINFUT.SubscribeExecutionData(txtKucoinSymbol.Text);
end;

procedure TfrmWebSocketClient.btnKucoinFutSubscribeLevel2MarketDataClick
  (Sender: TObject);
begin
  KUCOINFUT.SubscribeLevel2MarketData(txtKucoinSymbol.Text);
end;

procedure TfrmWebSocketClient.btnKucoinFutSubscribePositionChangeClick
  (Sender: TObject);
begin
  KUCOINFUT.SubscribePositionChange(txtKucoinSymbol.Text, True);
end;

procedure TfrmWebSocketClient.btnKucoinFutSubscribeSymbolTickerClick
  (Sender: TObject);
begin
  KUCOINFUT.SubscribeSymbolTickerV2(txtKucoinSymbol.Text);
end;

procedure TfrmWebSocketClient.btnKucoinFutSubscribeTradeOrdersClick
  (Sender: TObject);
begin
  KUCOINFUT.SubscribeTradeOrders(True);
end;

procedure TfrmWebSocketClient.btnKucoinFutUnSubscribeAccountBalanceClick
  (Sender: TObject);
begin
  KUCOINFUT.UnSubscribeAccountBalance(True);
end;

procedure TfrmWebSocketClient.btnKucoinFutUnSubscribeExecutionDataClick
  (Sender: TObject);
begin
  KUCOINFUT.UnSubscribeExecutionData(txtKucoinSymbol.Text);
end;

procedure TfrmWebSocketClient.btnKucoinFutUnSubscribeLevel2MarketDataClick
  (Sender: TObject);
begin
  KUCOINFUT.UnSubscribeLevel2MarketData(txtKucoinSymbol.Text);
end;

procedure TfrmWebSocketClient.btnKucoinFutUnSubscribePositionChangeClick
  (Sender: TObject);
begin
  KUCOINFUT.UnSubscribePositionChange(txtKucoinSymbol.Text, True);
end;

procedure TfrmWebSocketClient.btnKucoinFutUnSubscribeSymbolTickerClick
  (Sender: TObject);
begin
  KUCOINFUT.UnSubscribeSymbolTickerV2(txtKucoinSymbol.Text);
end;

procedure TfrmWebSocketClient.btnKucoinFutUnSubscribeTradeOrdersClick
  (Sender: TObject);
begin
  KUCOINFUT.UnSubscribeTradeOrders(True);
end;

procedure TfrmWebSocketClient.btnKucoinFuturesCancelAllOrdersClick
  (Sender: TObject);
begin
  DoLog(KUCOINFUT.REST_API.StopOrderMassCancellation(txtKucoinSymbol.Text));
  DoLog(KUCOINFUT.REST_API.LimitOrderMassCancellation(txtKucoinSymbol.Text));
end;

procedure TfrmWebSocketClient.btnKucoinFuturesLimitOrderClick(Sender: TObject);
var
  vSide: TsgcHTTPKucoinOrderSide;
begin
  if cboKucoinFuturesMarketOrderSide.itemIndex = 0 then
    vSide := kosBuy
  else
    vSide := kosSell;

  DoLog(KUCOINFUT.REST_API.PlaceMarketOrder(vSide, txtKucoinSymbol.Text,
    StrToInt(txtKucoinFuturesMarketSize.Text)));
end;

procedure TfrmWebSocketClient.btnKucoinFuturesMarketOrderClick(Sender: TObject);
var
  vSide: TsgcHTTPKucoinOrderSide;
  vFS: TFormatSettings;
begin
  vFS.DecimalSeparator := '.';
  vFS.ThousandSeparator := ',';

  if cboKucoinFuturesLimitOrderSide.itemIndex = 0 then
    vSide := kosBuy
  else
    vSide := kosSell;

  DoLog(KUCOINFUT.REST_API.PlaceLimitOrder(vSide, txtKucoinSymbol.Text,
    StrToInt(txtKucoinFuturesLimitSize.Text),
    StrToFloat(txtKucoinFuturesLimitPrice.Text, vFS)));
end;

procedure TfrmWebSocketClient.Button62Click(Sender: TObject);
begin
  DoLog(KUCOINFUT.REST_API.GetServerTime);
end;

procedure TfrmWebSocketClient.chkKucoinSandBoxClick(Sender: TObject);
begin
  KUCOIN.Kucoin.SandBox := chkKucoinSandBox.Checked;
  KUCOINFUT.Kucoin.SandBox := chkKucoinSandBox.Checked;

  tabKUCOINShow(nil);
end;

procedure TfrmWebSocketClient.DoServerKUCOINFUT;
begin
  DoClear;
  KUCOINFUT.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := WSClient.Specifications.RFC6455;

  txtKucoinSymbol.Text := 'XBTUSDTM';
end;

procedure TfrmWebSocketClient.txtKucoinApiKeyChange(Sender: TObject);
begin
  KUCOIN.Kucoin.ApiKey := txtKucoinApiKey.Text;
  KUCOINFUT.Kucoin.ApiKey := txtKucoinApiKey.Text;
end;

procedure TfrmWebSocketClient.txtKucoinApiPassphraseChange(Sender: TObject);
begin
  KUCOIN.Kucoin.ApiPassphrase := txtKucoinApiPassphrase.Text;
  KUCOINFUT.Kucoin.ApiPassphrase := txtKucoinApiPassphrase.Text;
end;

procedure TfrmWebSocketClient.txtKucoinApiSecretChange(Sender: TObject);
begin
  KUCOIN.Kucoin.ApiSecret := txtKucoinApiSecret.Text;
  KUCOINFUT.Kucoin.ApiSecret := txtKucoinApiSecret.Text;
end;

procedure TfrmWebSocketClient.DoClear;
begin
  KUCOIN.Client := nil;
  KUCOINFUT.Client := nil;
end;

```

