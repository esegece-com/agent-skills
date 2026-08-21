# TsgcWSAPI_Kraken_Futures - Example

Extracted from `uKraken.pas` in the **05.Crypto/08.Kraken** demo: the interface `uses` clause, the `TsgcWSAPI_Kraken_Futures` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Kraken_Futures](../reference/api/TsgcWSAPI_Kraken_Futures.md)
Source demo: `05.Crypto/08.Kraken` (file `uKraken.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_Kraken, sgcHTTP_API_Kraken;

    KRAKEN_FUTURES: TsgcWSAPI_Kraken_Futures;

procedure TfrmWebSocketClient.btnKrakenFuturesMarketOrderClick(Sender: TObject);
var
  vSide: TsgcHTTPKrakenFuturesOrderSide;
begin
  if cboKrakenFuturesMarketOrderSide.itemIndex = 0 then
    vSide := kosfBuy
  else
    vSide := kosfSell;

  DoLog(KRAKEN_FUTURES.REST_API.SendMarketOrder(vSide, txtKrakenRESTPair.Text,
    StrToInt(txtKrakenFuturesMarketOrderSize.Text)));
end;

procedure TfrmWebSocketClient.btnKrakenFuturesRestPrivateCancelAllOrdersClick
  (Sender: TObject);
begin
  DoLog(KRAKEN_FUTURES.REST_API.CancelAllOrders(txtKrakenRESTPair.Text));
end;

procedure TfrmWebSocketClient.btnKrakenFuturesRestPrivateGetAccountsClick
  (Sender: TObject);
begin
  DoLog(KRAKEN_FUTURES.REST_API.GetAccounts);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesRestPrivateGetFillsClick
  (Sender: TObject);
begin
  DoLog(KRAKEN_FUTURES.REST_API.GetFills);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesRestPrivateGetNotificationsClick
  (Sender: TObject);
begin
  DoLog(KRAKEN_FUTURES.REST_API.GetNotifications);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesRestPrivateGetOpenOrdersClick
  (Sender: TObject);
begin
  DoLog(KRAKEN_FUTURES.REST_API.GetOpenOrders);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesRestPrivateGetOpenPositionsClick
  (Sender: TObject);
begin
  DoLog(KRAKEN_FUTURES.REST_API.GetOpenPositions);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesRestPublicGetFeeSchedulesClick
  (Sender: TObject);
begin
  DoLog(KRAKEN_FUTURES.REST_API.GetFeeSchedules);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesRestPublicGetHistoryClick
  (Sender: TObject);
begin
  DoLog(KRAKEN_FUTURES.REST_API.GetHistory(txtKrakenRESTPair.Text));
end;

procedure TfrmWebSocketClient.btnKrakenFuturesRestPublicGetInstrumentsClick
  (Sender: TObject);
begin
  DoLog(KRAKEN_FUTURES.REST_API.GetInstruments);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesRestPublicGetOrderBookClick
  (Sender: TObject);
begin
  DoLog(KRAKEN_FUTURES.REST_API.GetOrderBook(txtKrakenRESTPair.Text));
end;

procedure TfrmWebSocketClient.btnKrakenFuturesRestPublicGetTickersClick
  (Sender: TObject);
begin
  DoLog(KRAKEN_FUTURES.REST_API.GetTickers);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesSubscribeAccountBalanceClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.SubscribeAccountBalanceAndMargins;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesSubscribeAccountLogClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.SubscribeAccountLog;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesSubscribeBookClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.SubscribeBook([txtKrakenPair.Text]);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesSubscribeFillsClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.SubscribeFills;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesSubscribeHeartbeatClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.SubscribeHeartBeat;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesSubscribeNotificationsClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.SubscribeNotifications;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesSubscribeOpenOrdersClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.SubscribeOpenOrders;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesSubscribeOpenOrdersVerboseClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.SubscribeOpenOrdersVerbose;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesSubscribeOpenPositionsClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.SubscribeOpenPositions;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesSubscribeTickerClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.SubscribeTicker([txtKrakenPair.Text]);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesSubscribeTickerLiteClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.SubscribeTickerLite([txtKrakenPair.Text]);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesSubscribeTradeClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.SubscribeTrade([txtKrakenPair.Text]);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesUnSubscribeAccountBalanceClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.UnSubscribeAccountBalanceAndMargins;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesUnSubscribeAccountLogClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.UnSubscribeAccountLog;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesUnSubscribeBookClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.UnSubscribeBook([txtKrakenPair.Text]);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesUnSubscribeFillsClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.UnSubscribeFills;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesUnSubscribeHeartbeatClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.UnSubscribeHeartBeat;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesUnSubscribeNotificationsClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.UnSubscribeNotifications;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesUnSubscribeOpenOrdersClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.UnSubscribeOpenOrders;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesUnSubscribeOpenOrdersVerboseClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.UnSubscribeOpenOrdersVerbose;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesUnSubscribeOpenPositionsClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.UnSubscribeOpenPositions;
end;

procedure TfrmWebSocketClient.btnKrakenFuturesUnSubscribeTickerClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.UnSubscribeTicker([txtKrakenPair.Text]);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesUnSubscribeTickerLiteClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.UnSubscribeTickerLite([txtKrakenPair.Text]);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesUnSubscribeTradeClick
  (Sender: TObject);
begin
  KRAKEN_FUTURES.UnSubscribeTrade([txtKrakenPair.Text]);
end;

procedure TfrmWebSocketClient.btnKrakenFuturesLimitOrderClick(Sender: TObject);
var
  vSide: TsgcHTTPKrakenFuturesOrderSide;
  vFS: TFormatSettings;
begin
  vFS.DecimalSeparator := '.';
  vFS.ThousandSeparator := ',';

  if cboKrakenFuturesLimitOrderSide.itemIndex = 0 then
    vSide := kosfBuy
  else
    vSide := kosfSell;

  DoLog(KRAKEN_FUTURES.REST_API.SendLimitOrder(vSide, txtKrakenRESTPair.Text,
    StrToInt(txtKrakenFuturesLimitOrderSize.Text),
    StrToFloat(txtKrakenFuturesLimitOrderPrice.Text, vFS)));
end;

procedure TfrmWebSocketClient.chkKrakenFuturesDemoClick(Sender: TObject);
begin
  KRAKEN_FUTURES.KRAKEN.Demo := chkKrakenFuturesDemo.Checked;
  if chkKrakenFuturesDemo.Checked then
    txtHost.Text := 'demo-futures.kraken.com'
  else
    txtHost.Text := 'futures.kraken.com';
end;

{ ... truncated, see the full demo at 05.Crypto/08.Kraken/uKraken.pas }
```

