# TsgcWSAPI_Coinbase - Example

Extracted from `uCoinbase.pas` in the **05.Crypto/09.Coinbase** demo: the interface `uses` clause, the `TsgcWSAPI_Coinbase` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Coinbase](../reference/api/TsgcWSAPI_Coinbase.md)
Source demo: `05.Crypto/09.Coinbase` (file `uCoinbase.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_Coinbase, sgcHTTP_API_Coinbase;

    COINBASE: TsgcWSAPI_Coinbase;

procedure TfrmWebSocketClient.btnCoinbaseGetOrderBookClick(Sender: TObject);
begin
  DoLog(COINBASE.REST_API.GetProductBook(txtCoinbaseProductId.Text));
end;

procedure TfrmWebSocketClient.btnCoinbaseGetProductClick(Sender: TObject);
begin
  DoLog(COINBASE.REST_API.GetProduct(txtCoinbaseProductId.Text));
end;

procedure TfrmWebSocketClient.btnCoinbaseListOrdersClick(Sender: TObject);
begin
  DoLog(COINBASE.REST_API.ListOrders);
end;

procedure TfrmWebSocketClient.btnCoinbaseGetProductsClick(Sender: TObject);
begin
  DoLog(COINBASE.REST_API.ListProducts);
end;

procedure TfrmWebSocketClient.btnCoinbaseGetCandlesClick(Sender: TObject);
begin
  DoLog(COINBASE.REST_API.GetProductCandles(txtCoinbaseProductId.Text,
    IntToStr(DateTimeToUnix(Trunc(Now))), IntToStr(DateTimeToUnix(Now)),
    'FIVE_MINUTE'));
end;

procedure TfrmWebSocketClient.btnCoinbaseGetTradesClick(Sender: TObject);
begin
  DoLog(COINBASE.REST_API.GetMarketTrades(txtCoinbaseProductId.Text));
end;

procedure TfrmWebSocketClient.btnCoinbaseLimitOrderClick(Sender: TObject);
var
  vSide: TsgcHTTPCoinbaseOrderSide;
  vFS: TFormatSettings;
begin
  vFS.DecimalSeparator := '.';
  vFS.ThousandSeparator := ',';

  if cboCoinbaseLimitOrderSide.itemIndex = 0 then
    vSide := coisBuy
  else
    vSide := coisSell;

  DoLog(COINBASE.REST_API.PlaceLimitOrder(vSide, txtCoinbaseProductId.Text,
    StrToFloat(txtCoinbaseLimitOrderAmount.Text, vFS), 0,
    StrToFloat(txtCoinbaseLimitOrderPrice.Text, vFS)));
end;

procedure TfrmWebSocketClient.btnCoinbaseListProductsClick(Sender: TObject);
begin
  DoLog(COINBASE.REST_API.ListProducts);
end;

procedure TfrmWebSocketClient.btnCoinbaseGetTransactionSummaryClick(Sender: TObject);
begin
  DoLog(COINBASE.REST_API.GetTransactionSummary);
end;

procedure TfrmWebSocketClient.btnCoinbaseListPortfoliosClick(Sender: TObject);
begin
  DoLog(COINBASE.REST_API.ListPortfolios);
end;

procedure TfrmWebSocketClient.btnCoinbaseGetBestBidAskClick(Sender: TObject);
begin
  DoLog(COINBASE.REST_API.GetBestBidAsk);
end;

procedure TfrmWebSocketClient.btnCoinbaseMarketOrderClick(Sender: TObject);
var
  vSide: TsgcHTTPCoinbaseOrderSide;
  vFS: TFormatSettings;
begin
  vFS.DecimalSeparator := '.';
  vFS.ThousandSeparator := ',';

  if cboCoinbaseMarketOrderSide.itemIndex = 0 then
    vSide := coisBuy
  else
    vSide := coisSell;

  DoLog(COINBASE.REST_API.PlaceMarketOrder(vSide, txtCoinbaseProductId.Text,
    StrToFloat(txtCoinbaseMarketOrderAmount.Text, vFS), 0));
end;

procedure TfrmWebSocketClient.btnCoinbaseRestListAccountsClick(Sender: TObject);
begin
  DoLog(COINBASE.REST_API.ListAccounts);
end;

procedure TfrmWebSocketClient.btnCoinbaseSubscribeHeartBeatClick
  (Sender: TObject);
begin
  COINBASE.SubscribeHeartBeat;
end;

procedure TfrmWebSocketClient.btnCoinbaseSubscribeLevel2Click(Sender: TObject);
begin
  COINBASE.SubscribeLevel2(txtCoinbaseProductId.Text);
end;

procedure TfrmWebSocketClient.btnCoinbaseSubscribeStatusClick(Sender: TObject);
begin
  COINBASE.SubscribeStatus(txtCoinbaseProductId.Text);
end;

procedure TfrmWebSocketClient.btnCoinbaseSubscribeTickerClick(Sender: TObject);
begin
  COINBASE.SubscribeTicker(txtCoinbaseProductId.Text);
end;

procedure TfrmWebSocketClient.btnCoinbaseUnSubscribeHeartBeatClick
  (Sender: TObject);
begin
  COINBASE.UnSubscribeHeartBeat;
end;

procedure TfrmWebSocketClient.btnCoinbaseUnSubscribeLevel2Click
  (Sender: TObject);
begin
  COINBASE.UnSubscribeLevel2(txtCoinbaseProductId.Text);
end;

procedure TfrmWebSocketClient.btnCoinbaseUnSubscribeStatusClick
  (Sender: TObject);
begin
  COINBASE.UnSubscribeStatus(txtCoinbaseProductId.Text);
end;

procedure TfrmWebSocketClient.btnCoinbaseUnSubscribeTickerClick
  (Sender: TObject);
begin
  COINBASE.UnSubscribeTicker(txtCoinbaseProductId.Text);
end;

procedure TfrmWebSocketClient.btnCoinbaseSubscribeUserClick(Sender: TObject);
begin
  COINBASE.SubscribeUser(txtCoinbaseProductId.Text);
end;

procedure TfrmWebSocketClient.btnCoinbaseUnSubscribeUserClick(Sender: TObject);
begin
  COINBASE.UnSubscribeUser(txtCoinbaseProductId.Text);
end;

procedure TfrmWebSocketClient.Button16Click(Sender: TObject);
begin
  DoLog(COINBASE.REST_API.GetTime);
end;

procedure TfrmWebSocketClient.chkCoinbaseSandboxClick(Sender: TObject);
begin
  COINBASE.COINBASE.SandBox := chkCoinbaseSandbox.Checked;
  DoServerCOINBASE;
end;

procedure TfrmWebSocketClient.chkCoinbaseWebSocketUserClick(Sender: TObject);
begin
  Coinbase.Coinbase.UserEndpoint := chkCoinbaseWebSocketUser.Checked;
  tabCoinbaseShow(nil);
end;

procedure TfrmWebSocketClient.COINBASECoinbaseError(Sender: TObject;
  aError, aReason, aRawMessage: string);
begin
  DoLog('#coinbase error: ' + aError + ' ' + aReason);
end;

procedure TfrmWebSocketClient.COINBASECoinbaseHTTPException(Sender: TObject;
  E: Exception);
begin
  DoLog('#coinbase HTTP exception: ' + E.Message);
end;

procedure TfrmWebSocketClient.COINBASECoinbaseMessage(Sender: TObject;
  aType, aRawMessage: string);
begin
  DoLog('#coinbase message: ' + aRawMessage);
end;

procedure TfrmWebSocketClient.COINBASECoinbaseSubscriptions(Sender: TObject;
  aSubscription: string);
begin
  DoLog('#coinbase subscriptions: ' + aSubscription);
end;

procedure TfrmWebSocketClient.COINBASEconnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected coinbase');
end;

procedure TfrmWebSocketClient.COINBASEDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected coinbase');
end;

procedure TfrmWebSocketClient.DoServerCOINBASE;
begin
  DoClear;
  COINBASE.Client := WSClient;

  txtParameters.Text := '/';
  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := WSClient.Specifications.RFC6455;
end;

procedure TfrmWebSocketClient.txtCoinbaseApiKeyChange(Sender: TObject);
begin
  COINBASE.COINBASE.ApiKey := txtCoinbaseApiKey.Text;
end;

procedure TfrmWebSocketClient.txtCoinbaseApiSecretChange(Sender: TObject);
begin
  COINBASE.COINBASE.ApiSecret := txtCoinbaseApiSecret.Text;
end;

procedure TfrmWebSocketClient.DoClear;
begin
  COINBASE.Client := nil;
end;

```

