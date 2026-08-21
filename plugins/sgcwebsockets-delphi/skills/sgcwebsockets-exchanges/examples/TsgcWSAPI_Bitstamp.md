# TsgcWSAPI_Bitstamp - Example

Extracted from `uBitstamp.pas` in the **05.Crypto/02.Bitstamp** demo: the interface `uses` clause, the `TsgcWSAPI_Bitstamp` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Bitstamp](../reference/api/TsgcWSAPI_Bitstamp.md)
Source demo: `05.Crypto/02.Bitstamp` (file `uBitstamp.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_Bitstamp;

    BITSTAMP: TsgcWSAPI_Bitstamp;

procedure TfrmWebSocketClient.BITSTAMPConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.BITSTAMPDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.BITSTAMPMessage(Connection: TsgcWSConnection;
  const Text: string);
begin
  DoLog(Text);
end;

procedure TfrmWebSocketClient.BITSTAMPPusherConnect(Sender: TObject;
  Socket_id: string; Timeout: Integer);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.BITSTAMPPusherError(Sender: TObject;
  Code: Integer; Msg: string);
begin
  DoLog('#error: ' + Msg);
end;

procedure TfrmWebSocketClient.BITSTAMPPusherEvent(Sender: TObject;
  Event, Channel, Data: string);
begin
  DoLog('Event: ' + Event + ' Channel: ' + Channel + ' ' + Data);
end;

procedure TfrmWebSocketClient.BITSTAMPPusherSubscribe(Sender: TObject;
  Channel, Data: string);
begin
  DoLog('#subscribed: ' + Channel);
end;

procedure TfrmWebSocketClient.btnFullOrderBookBITSTAMPClick(Sender: TObject);
begin
  BITSTAMP.SubscribeLiveFullOrderBook(txtBitstampCurrency.Text);
end;

procedure TfrmWebSocketClient.btnLiveOrdersBITSTAMPClick(Sender: TObject);
begin
  BITSTAMP.SubscribeLiveOrders(txtBitstampCurrency.Text);
end;

procedure TfrmWebSocketClient.btnOrderBookBITSTAMPClick(Sender: TObject);
begin
  BITSTAMP.SubscribeLiveOrderBook(txtBitstampCurrency.Text);
end;

procedure TfrmWebSocketClient.btnTickerBITSTAMPClick(Sender: TObject);
begin
  BITSTAMP.SubscribeLiveTicker(txtBitstampCurrency.Text);
end;

procedure TfrmWebSocketClient.btnDetailOrderBookBITSTAMPClick(Sender: TObject);
begin
  BITSTAMP.SubscribeLiveDetailOrderBook(txtBitstampCurrency.Text);
end;

procedure TfrmWebSocketClient.btnBitstampAccountBalancesClick(Sender: TObject);
begin
  DoLog(BITSTAMP.REST_API.GetAccountBalances);
end;

procedure TfrmWebSocketClient.btnBitstampAllOpenOrdersClick(Sender: TObject);
begin
  DoLog(BITSTAMP.REST_API.GetAllOpenOrders);
end;

procedure TfrmWebSocketClient.btnBitstampCancelAllOrdersClick(Sender: TObject);
begin
  DoLog(BITSTAMP.REST_API.CancelAllOrders);
end;

procedure TfrmWebSocketClient.btnBitstampCurrenciesClick(Sender: TObject);
begin
  DoLog(BITSTAMP.REST_API.GetCurrencies);
end;

procedure TfrmWebSocketClient.btnBitstampCurrencyPairTickerClick
  (Sender: TObject);
begin
  DoLog(BITSTAMP.REST_API.GetCurrencyPairTicker(txtBitstampCurrency.Text));
end;

procedure TfrmWebSocketClient.btnBitstampEURUSDClick(Sender: TObject);
begin
  DoLog(BITSTAMP.REST_API.GetEURUSDConversionRate);
end;

procedure TfrmWebSocketClient.btnBitstampLimitOrderClick(Sender: TObject);
begin
  if cboBitstampLimitSide.itemIndex = 0 then
    DoLog(BITSTAMP.REST_API.BuyLimitOrder(txtBitstampCurrency.Text,
      txtBitstampLimitAmount.Text, txtBitstampLimitPrice.Text))
  else
    DoLog(BITSTAMP.REST_API.SellLimitOrder(txtBitstampCurrency.Text,
      txtBitstampLimitAmount.Text, txtBitstampLimitPrice.Text));
end;

procedure TfrmWebSocketClient.btnBitstampMarketOrderClick(Sender: TObject);
begin
  if cboBitstampMarketSide.itemIndex = 0 then
    DoLog(BITSTAMP.REST_API.BuyMarketOrder(txtBitstampCurrency.Text,
      txtBitstampMarketAmount.Text))
  else
    DoLog(BITSTAMP.REST_API.SellMarketOrder(txtBitstampCurrency.Text,
      txtBitstampMarketAmount.Text));
end;

procedure TfrmWebSocketClient.btnBitstampOrderBookClick(Sender: TObject);
begin
  DoLog(BITSTAMP.REST_API.GetOrderBook(txtBitstampCurrency.Text));
end;

procedure TfrmWebSocketClient.btnBitstampPrivateOrdersClick(Sender: TObject);
begin
  BITSTAMP.SubscribeMyOrders(txtBitstampCurrency.Text);
end;

procedure TfrmWebSocketClient.btnBitstampPrivateTradesClick(Sender: TObject);
begin
  BITSTAMP.SubscribeMyTrades(txtBitstampCurrency.Text);
end;

procedure TfrmWebSocketClient.btnBitstampUserTransactionsClick(Sender: TObject);
begin
  DoLog(BITSTAMP.REST_API.GetUserTransactions);
end;

procedure TfrmWebSocketClient.btnBitstampTradingFeesClick(Sender: TObject);
begin
  DoLog(BITSTAMP.REST_API.GetTradingFees);
end;

procedure TfrmWebSocketClient.btnBitstampWithdrawalFeesClick(Sender: TObject);
begin
  DoLog(BITSTAMP.REST_API.GetWithdrawalFees);
end;

procedure TfrmWebSocketClient.btnBitstampDepositAddressClick(Sender: TObject);
begin
  DoLog(BITSTAMP.REST_API.GetCryptoDepositAddress('btc'));
end;

procedure TfrmWebSocketClient.btnBitstampEarnSubscriptionsClick(Sender: TObject);
begin
  DoLog(BITSTAMP.REST_API.GetEarnSubscriptions);
end;

procedure TfrmWebSocketClient.btnBitstampEarnTransactionsClick(Sender: TObject);
begin
  DoLog(BITSTAMP.REST_API.GetEarnTransactions);
end;

procedure TfrmWebSocketClient.btnBitstampTravelRuleVASPsClick(Sender: TObject);
begin
  DoLog(BITSTAMP.REST_API.GetTravelRuleVASPs);
end;

procedure TfrmWebSocketClient.btnBitstampMarketsClick(Sender: TObject);
begin
  DoLog(BITSTAMP.REST_API.GetMarkets);
end;

procedure TfrmWebSocketClient.DoServerBITSTAMP;
begin
  DoClear;
  BITSTAMP.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := True;
end;

procedure TfrmWebSocketClient.txtBistampAPIChange(Sender: TObject);
begin
  BITSTAMP.Bitstamp.ApiKey := txtBistampAPI.Text;
end;

procedure TfrmWebSocketClient.txtBitstampSecretChange(Sender: TObject);
begin
  BITSTAMP.Bitstamp.ApiSecret := txtBitstampSecret.Text;
end;

procedure TfrmWebSocketClient.DoClear;
begin
  BITSTAMP.Client := nil;
end;

```

