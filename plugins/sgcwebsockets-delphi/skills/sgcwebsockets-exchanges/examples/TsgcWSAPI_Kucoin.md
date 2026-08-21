# TsgcWSAPI_Kucoin - Example

Extracted from `uKucoin.pas` in the **05.Crypto/11.Kucoin** demo: the interface `uses` clause, the `TsgcWSAPI_Kucoin` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Kucoin](../reference/api/TsgcWSAPI_Kucoin.md)
Source demo: `05.Crypto/11.Kucoin` (file `uKucoin.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_Kucoin, sgcHTTP_API_Kucoin;

    KUCOIN: TsgcWSAPI_Kucoin;

procedure TfrmWebSocketClient.btnKucoinSubscribeLevel1Click(Sender: TObject);
begin
  KUCOIN.SubscribeLevel1(txtKucoinSymbol.Text);
end;

procedure TfrmWebSocketClient.btnKucoinUnSubscribeLevel1Click(Sender: TObject);
begin
  KUCOIN.UnSubscribeLevel1(txtKucoinSymbol.Text);
end;

procedure TfrmWebSocketClient.btnKucoinGetDepositAddressesClick(
  Sender: TObject);
begin
  DoLog(KUCOIN.REST_API.GetDepositAddresses(txtKucoinSymbol.Text));
end;

procedure TfrmWebSocketClient.btnKucoinGetTradeFeesClick(Sender: TObject);
begin
  DoLog(KUCOIN.REST_API.GetTradeFees(txtKucoinSymbol.Text));
end;

procedure TfrmWebSocketClient.btnKucoinGetPartOrderBook1Click(
  Sender: TObject);
begin
  DoLog(KUCOIN.REST_API.GetPartOrderBook1(txtKucoinSymbol.Text));
end;

procedure TfrmWebSocketClient.btnKucoinGet24hrStatsClick(Sender: TObject);
begin
  DoLog(KUCOIN.REST_API.Get24hrStats(txtKucoinSymbol.Text));
end;

procedure TfrmWebSocketClient.btnKucoinGetAllSubaccountsClick(Sender: TObject);
begin
  DoLog(KUCOIN.REST_API.GetAllSubAccounts);
end;

procedure TfrmWebSocketClient.btnKucoinGetRecentOrdersClick(Sender: TObject);
begin
  DoLog(KUCOIN.REST_API.GetRecentOrders);
end;

procedure TfrmWebSocketClient.btnKucoinGetTickerClick(Sender: TObject);
begin
  DoLog(KUCOIN.REST_API.GetTicker(txtKucoinSymbol.Text));
end;

procedure TfrmWebSocketClient.btnKucoinListAccountsClick(Sender: TObject);
begin
  DoLog(KUCOIN.REST_API.GetListAccounts);
end;

procedure TfrmWebSocketClient.btnKucoinListOrdersClick(Sender: TObject);
begin
  DoLog(KUCOIN.REST_API.ListOrders());
end;

procedure TfrmWebSocketClient.btnKucoinServerTimeClick(Sender: TObject);
begin
  DoLog(KUCOIN.REST_API.GetServerTime);
end;

procedure TfrmWebSocketClient.btnKucoinServiceStatusClick(Sender: TObject);
begin
  DoLog(KUCOIN.REST_API.GetServiceStatus);
end;

procedure TfrmWebSocketClient.btnKucoinStockCancelAllOrdersClick
  (Sender: TObject);
begin
  DoLog(KUCOIN.REST_API.CancelAllOrders(txtKucoinSymbol.Text));
end;

procedure TfrmWebSocketClient.btnKucoinStockLimitOrderClick(Sender: TObject);
var
  vSide: TsgcHTTPKucoinOrderSide;
  vFS: TFormatSettings;
begin
  vFS.DecimalSeparator := '.';
  vFS.ThousandSeparator := ',';

  if cboKucoinStockLimitOrderSide.itemIndex = 0 then
    vSide := kosBuy
  else
    vSide := kosSell;

  DoLog(KUCOIN.REST_API.PlaceLimitOrder(vSide, txtKucoinSymbol.Text,
    StrToFloat(txtKucoinStockLimitSize.Text, vFS),
    StrToFloat(txtKucoinStockLimitPrice.Text, vFS)));
end;

procedure TfrmWebSocketClient.btnKucoinStockMarketOrderClick(Sender: TObject);
var
  vSide: TsgcHTTPKucoinOrderSide;
  vFS: TFormatSettings;
begin
  vFS.DecimalSeparator := '.';
  vFS.ThousandSeparator := ',';

  if cboKucoinStockMarketOrderSide.itemIndex = 0 then
    vSide := kosBuy
  else
    vSide := kosSell;

  DoLog(KUCOIN.REST_API.PlaceMarketOrder(vSide, txtKucoinSymbol.Text,
    StrToFloat(txtKucoinStockMarketSize.Text, vFS)));
end;

procedure TfrmWebSocketClient.btnKucoinSubscribeAccountBalanceClick
  (Sender: TObject);
begin
  KUCOIN.SubscribeAccountBalance(True);
end;

procedure TfrmWebSocketClient.btnKucoinSubscribeLevel2MarketDataClick
  (Sender: TObject);
begin
  KUCOIN.SubscribeLevel2MarketData(txtKucoinSymbol.Text);
end;

procedure TfrmWebSocketClient.btnKucoinSubscribePositionStatusClick
  (Sender: TObject);
begin
  KUCOIN.SubscribePositionStatus(True);
end;

procedure TfrmWebSocketClient.btnKucoinSubscribeSymbolSnapshotClick
  (Sender: TObject);
begin
  KUCOIN.SubscribeSymbolSnapshot(txtKucoinSymbol.Text);
end;

procedure TfrmWebSocketClient.btnKucoinSubscribeSymbolTickerClick
  (Sender: TObject);
begin
  KUCOIN.SubscribeSymbolTicker(txtKucoinSymbol.Text);
end;

procedure TfrmWebSocketClient.btnKucoinSubscribeTradeOrdersClick
  (Sender: TObject);
begin
  KUCOIN.SubscribeTradeOrders(True);
end;

procedure TfrmWebSocketClient.btnKucoinUnSubscribeAccountBalanceClick
  (Sender: TObject);
begin
  KUCOIN.UnSubscribeAccountBalance(True);
end;

procedure TfrmWebSocketClient.btnKucoinUnSubscribeLevel2MarketDataClick
  (Sender: TObject);
begin
  KUCOIN.UnSubscribeLevel2MarketData(txtKucoinSymbol.Text);
end;

procedure TfrmWebSocketClient.btnKucoinUnSubscribePositionStatusClick
  (Sender: TObject);
begin
  KUCOIN.UnSubscribePositionStatus(True);
end;

procedure TfrmWebSocketClient.btnKucoinUnSubscribeSymbolSnapshotClick
  (Sender: TObject);
begin
  KUCOIN.UnSubscribeSymbolSnapshot(txtKucoinSymbol.Text);
end;

procedure TfrmWebSocketClient.btnKucoinUnSubscribeSymbolTickerClick
  (Sender: TObject);
begin
  KUCOIN.UnSubscribeSymbolTicker(txtKucoinSymbol.Text);
end;

procedure TfrmWebSocketClient.btnKucoinUnSubscribeTradeOrdersClick
  (Sender: TObject);
begin
  KUCOIN.UnSubscribeTradeOrders(True);
end;

procedure TfrmWebSocketClient.chkKucoinSandBoxClick(Sender: TObject);
begin
  KUCOIN.Kucoin.SandBox := chkKucoinSandBox.Checked;
  KUCOINFUT.Kucoin.SandBox := chkKucoinSandBox.Checked;

  tabKUCOINShow(nil);
end;

procedure TfrmWebSocketClient.DoServerKUCOIN;
begin
  DoClear;
  KUCOIN.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := WSClient.Specifications.RFC6455;

  txtKucoinSymbol.Text := 'BTC-USDT';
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

