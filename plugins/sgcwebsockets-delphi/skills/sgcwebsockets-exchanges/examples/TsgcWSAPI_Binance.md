# TsgcWSAPI_Binance - Example

Extracted from `uBinance.pas` in the **05.Crypto/01.Binance** demo: the interface `uses` clause, the `TsgcWSAPI_Binance` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Binance](../reference/api/TsgcWSAPI_Binance.md)
Source demo: `05.Crypto/01.Binance` (file `uBinance.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_Binance, sgcHTTP_API_Binance;

    BINANCE: TsgcWSAPI_Binance;

procedure TfrmWebSocketClient.BINANCEBinanceHTTPException(Sender: TObject;
  E: Exception);
begin
  DoLog('#Binance Exception: ' + E.Message);
end;

procedure TfrmWebSocketClient.BINANCEFUTBinanceHTTPException(Sender: TObject;
  E: Exception);
begin
  DoLog('#Binance Exception: ' + E.Message);
end;

procedure TfrmWebSocketClient.btnAccountTradeListClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetAccountTradeList(txtBinanceRestSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBinance24hrTickerClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.Get24hrTicker(txtBinanceRestSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBinanceAccountInformationClick
  (Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetAccountInformation);
end;

procedure TfrmWebSocketClient.btnBinanceAggregateTradesClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetAggregateTrades(txtBinanceRestSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBinanceAllOrdersClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetAllOrders(txtBinanceRestSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBinanceAveragePriceClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetAveragePrice(txtBinanceRestSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBinanceBookTickerClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetBookTicker(txtBinanceRestSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBinanceExchangeInformationClick
  (Sender: TObject);
begin
  DoLog(LeftStr(BINANCE.REST_API.GetExchangeInformation, 2000));
end;

procedure TfrmWebSocketClient.btnBinanceUIKLinesClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetUIKLines(txtBinanceRestSymbol.Text, bcih1h));
end;

procedure TfrmWebSocketClient.btnBinanceRollingTickerClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetRollingWindowTicker(txtBinanceRestSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBinanceTradingDayTickerClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetTradingDayTicker(txtBinanceRestSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBinanceAccountCommissionClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetAccountCommission(txtBinanceRestSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBinanceRateLimitUsageClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetOrderRateLimitUsage);
end;

procedure TfrmWebSocketClient.btnBinanceHistoricalTradesClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetHistoricalTrades(txtBinanceRestSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBinanceKLinesClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetKLines(txtBinanceRestSymbol.Text, bcih5m));
end;

procedure TfrmWebSocketClient.btnBinanceOpenOrdersClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetOpenOrders);
end;

procedure TfrmWebSocketClient.btnBinancePingClick(Sender: TObject);
begin
  if BINANCE.REST_API.Ping then
    DoLog('Ping ok')
  else
    DoLog('Ping error');
end;

procedure TfrmWebSocketClient.btnBinancePriceTickerClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetPriceTicker(txtBinanceRestSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBinanceServerTimeClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetServerTime);
end;

procedure TfrmWebSocketClient.btnBinanceTradesClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetTrades(txtBinanceRestSymbol.Text));
end;

procedure TfrmWebSocketClient.Button1Click(Sender: TObject);
begin
  BINANCE.SubscribeAggregateTrades(txtBinanceSymbol.Text);
end;

procedure TfrmWebSocketClient.Button2Click(Sender: TObject);
begin
  BINANCE.SubscribeTrades(txtBinanceSymbol.Text);
end;

procedure TfrmWebSocketClient.Button3Click(Sender: TObject);
begin
  BINANCE.SubscribeKLine(txtBinanceSymbol.Text, bci5m);
end;

procedure TfrmWebSocketClient.Button4Click(Sender: TObject);
begin
  BINANCE.SubscribeTicker(txtBinanceSymbol.Text);
end;

procedure TfrmWebSocketClient.Button5Click(Sender: TObject);
begin
  BINANCE.SubscribeAllMarketTickers;
end;

procedure TfrmWebSocketClient.Button6Click(Sender: TObject);
begin
  BINANCE.SubscribePartialBookDepth(txtBinanceSymbol.Text, bde5);
end;

procedure TfrmWebSocketClient.Button7Click(Sender: TObject);
begin
  BINANCE.SubscribeDiffDepth(txtBinanceSymbol.Text);
end;

procedure TfrmWebSocketClient.btnBinanceOrderBookClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetOrderBook(txtBinanceRestSymbol.Text));
end;

procedure TfrmWebSocketClient.Button10Click(Sender: TObject);
begin
  BINANCE.UnSubscribeKLine(txtBinanceSymbol.Text, bci5m);
end;

procedure TfrmWebSocketClient.Button11Click(Sender: TObject);
begin
  BINANCE.UnSubscribeTicker(txtBinanceSymbol.Text);
end;

procedure TfrmWebSocketClient.Button12Click(Sender: TObject);
begin
  BINANCE.UnSubscribeAllMarketTickers;
end;

procedure TfrmWebSocketClient.Button13Click(Sender: TObject);
begin
  BINANCE.UnSubscribePartialBookDepth(txtBinanceSymbol.Text, bde5);
end;

procedure TfrmWebSocketClient.Button14Click(Sender: TObject);
begin
  BINANCE.UnSubscribeDiffDepth(txtBinanceSymbol.Text);
end;

procedure TfrmWebSocketClient.btnBinanceFutServerTimeClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetServerTime);
end;

procedure TfrmWebSocketClient.btnBinanceWalletAccountApiTradingStatusClick
  (Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetWalletAccountAPITradingStatus);
end;

procedure TfrmWebSocketClient.btnBinanceWalletAccountStatusClick
  (Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetWalletAccountStatus);
end;

procedure TfrmWebSocketClient.btnBinanceWalletSystemStatusClick
  (Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetWalletSystemStatus);
end;

procedure TfrmWebSocketClient.btnBinanceWalletAllCoinsClick(Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetWalletAllCoinsInformation);
end;

procedure TfrmWebSocketClient.btnBinanceWalletApiKeyPermissionClick
  (Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetWalletApiKeyPermission);
end;

procedure TfrmWebSocketClient.btnBinanceWalletDailySnapshotClick
  (Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetWalletDailyAccountSnapshot);
end;

procedure TfrmWebSocketClient.btnBinanceWalletDepositHistoryClick
  (Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetWalletDepositHistory);
end;

procedure TfrmWebSocketClient.btnBinanceWalletWithdrawClick(Sender: TObject);
var
  vFS: TFormatSettings;
begin
  vFS.DecimalSeparator := '.';
  vFS.ThousandSeparator := ',';

  DoLog(BINANCE.REST_API.WalletWithdraw(txtBinanceWalletCoin.Text,
    txtBinanceWalletAddress.Text,
    StrToFloat(txtBinanceWalletAmount.Text, vFS)));
end;

procedure TfrmWebSocketClient.btnBinanceWalletWithdrawHistoryClick
  (Sender: TObject);
begin
  DoLog(BINANCE.REST_API.GetWalletWithdrawHistory);
end;

procedure TfrmWebSocketClient.Button8Click(Sender: TObject);
begin
  BINANCE.UnSubscribeAggregateTrades(txtBinanceSymbol.Text);
end;

procedure TfrmWebSocketClient.Button9Click(Sender: TObject);
begin
  BINANCE.UnSubscribeTrades(txtBinanceSymbol.Text);
end;

procedure TfrmWebSocketClient.chkBinanceUSClick(Sender: TObject);
begin
  BINANCE.Binance.BinanceUS := chkBinanceUS.Checked;

  tabBINANCEShow(nil);
end;

procedure TfrmWebSocketClient.chkTestNetClick(Sender: TObject);
begin
  BINANCE.Binance.TestNet := chkTestNet.Checked;
  BINANCEFUT.Binance.TestNet := chkTestNet.Checked;

  tabBINANCEShow(nil);
end;

{ ... truncated, see the full demo at 05.Crypto/01.Binance/uBinance.pas }
```

