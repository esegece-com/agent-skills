# TsgcWSAPI_Bybit - Example

Extracted from `uBybit.pas` in the **05.Crypto/14.Bybit** demo: the interface `uses` clause, the `TsgcWSAPI_Bybit` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Bybit](../reference/api/TsgcWSAPI_Bybit.md)
Source demo: `05.Crypto/14.Bybit` (file `uBybit.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_Bybit, sgcHTTP_API_Bybit;

    Bybit: TsgcWSAPI_Bybit;

procedure TfrmWebSocketClient.btnBybitSubscribeExecutionClick(Sender: TObject);
begin
  Bybit.SubscribeExecution;
end;

procedure TfrmWebSocketClient.btnBybitSubscribeKLineClick(Sender: TObject);
begin
  Bybit.SubscribeKLine(txtBybitSymbol.Text);
end;

procedure TfrmWebSocketClient.btnBybitSubscribeOrderBookClick(Sender: TObject);
begin
  Bybit.SubscribeOrderBook(txtBybitSymbol.Text);
end;

procedure TfrmWebSocketClient.btnBybitSubscribeOrderClick(Sender: TObject);
begin
  Bybit.SubscribeOrder;
end;

procedure TfrmWebSocketClient.btnBybitSubscribePositionClick(Sender: TObject);
begin
  Bybit.SubscribePosition;
end;

procedure TfrmWebSocketClient.btnBybitSubscribeTickersClick(Sender: TObject);
begin
  Bybit.SubscribeTicker(txtBybitSymbol.Text);
end;

procedure TfrmWebSocketClient.btnBybitSubscribeTradeClick(Sender: TObject);
begin
  Bybit.SubscribeTrade(txtBybitSymbol.Text);
end;

procedure TfrmWebSocketClient.btnBybitUnSubscribeExecutionClick
  (Sender: TObject);
begin
  Bybit.UnSubscribeExecution;
end;

procedure TfrmWebSocketClient.btnBybitUnSubscribeKLineClick(Sender: TObject);
begin
  Bybit.UnSubscribeKLine(txtBybitSymbol.Text);
end;

procedure TfrmWebSocketClient.btnBybitUnSubscribeOrderBookClick
  (Sender: TObject);
begin
  Bybit.UnSubscribeOrderBook(txtBybitSymbol.Text);
end;

procedure TfrmWebSocketClient.btnBybitUnSubscribeOrderClick(Sender: TObject);
begin
  Bybit.UnSubscribeOrder;
end;

procedure TfrmWebSocketClient.btnBybitUnSubscribePositionClick(Sender: TObject);
begin
  Bybit.UnSubscribePosition;
end;

procedure TfrmWebSocketClient.btnBybitUnSubscribeTickersClick(Sender: TObject);
begin
  Bybit.UnSubscribeTicker(txtBybitSymbol.Text);
end;

procedure TfrmWebSocketClient.btnBybitUnSubscribeTradeClick(Sender: TObject);
begin
  Bybit.UnSubscribeTrade(txtBybitSymbol.Text);
end;

procedure TfrmWebSocketClient.btnBybitRESTGetServerTimeClick(Sender: TObject);
begin
  DoLog(Bybit.REST_API.GetServerTime);
end;

procedure TfrmWebSocketClient.btnBybitCancelAllOrdersClick(Sender: TObject);
begin
  DoLog(Bybit.REST_API.CancelAllOrders(txtBybitSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBybitLimitOrderClick(Sender: TObject);
var
  vSide: TsgcHTTPBybitOrderSide;
begin
  if cboBybitMarketOrder.itemIndex = 0 then
    vSide := bbosBuy
  else
    vSide := bbosSell;

  DoLog(Bybit.REST_API.PlaceLimitOrder(txtBybitSymbol.Text, vSide,
    txtBybitLimitQuantity.Text, txtBybitLimitPrice.Text));
end;

procedure TfrmWebSocketClient.btnBybitMarketOrderClick(Sender: TObject);
var
  vSide: TsgcHTTPBybitOrderSide;
begin
  if cboBybitMarketOrder.itemIndex = 0 then
    vSide := bbosBuy
  else
    vSide := bbosSell;

  DoLog(Bybit.REST_API.PlaceMarketOrder(txtBybitSymbol.Text, vSide,
    txtBybitMarketQuantity.Text));
end;

procedure TfrmWebSocketClient.btnBybitOrderBookClick(Sender: TObject);
begin
  DoLog(Bybit.REST_API.GetOrderBook(txtBybitSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBybitGetPositionClick(Sender: TObject);
begin
  DoLog(Bybit.REST_API.GetPositionInfo(txtBybitSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBybitGetWalletBalanceClick(Sender: TObject);
begin
  DoLog(Bybit.REST_API.GetWalletBalance('SPOT'));
end;

procedure TfrmWebSocketClient.btnBybitInstrumentsInfoClick(Sender: TObject);
begin
  DoLog(Bybit.REST_API.GetInstrumentsInfo(txtBybitSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBybitITickersClick(Sender: TObject);
begin
  DoLog(Bybit.REST_API.GetTickers(txtBybitSymbol.Text));
end;

procedure TfrmWebSocketClient.BybitBybitAuthentication(Sender: TObject;
  aSuccess: Boolean; const aError, aRawMessage: string);
begin
  if aSuccess then
    DoLog('#Bybit Authenticated')
  else
    DoLog('#Bybit Authenticated error: ' + aError);
end;

procedure TfrmWebSocketClient.BybitBybitData(Sender: TObject;
  const aData: string);
begin
  DoLog(aData);
end;

procedure TfrmWebSocketClient.BybitBybitError(Sender: TObject;
  aErrorCode: string; const aErrorMessage, aRawMessage: string);
begin
  DoLog('#Bybit Error: ' + aErrorMessage);
end;

procedure TfrmWebSocketClient.BybitBybitSubscribe(Sender: TObject;
  const aReqId: string; aSuccess: Boolean; const aError, aRawMessage: string);
begin
  if aSuccess then
    DoLog('#Bybit subscribe ok ' + aReqId)
  else
    DoLog('#Bybit subscribe error ' + aError);
end;

procedure TfrmWebSocketClient.BybitBybitUnSubscribe(Sender: TObject;
  const aReqId: string; aSuccess: Boolean; const aError, aRawMessage: string);
begin
  if aSuccess then
    DoLog('#Bybit unsubscribe ok ' + aReqId)
  else
    DoLog('#Bybit unsubscribe error ' + aError);
end;

procedure TfrmWebSocketClient.BybitConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.BybitDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.chkBybitTestNetClick(Sender: TObject);
begin
  Bybit.Bybit.TestNet := chkBybitTestNet.Checked;

  DoServerBybit(PageControl8.ActivePageIndex);
end;

procedure TfrmWebSocketClient.DoServerBybit(aClient: Integer);
begin
  DoClear;
  Bybit.Client := WSClient;
  case aClient of
    0:
      Bybit.BybitClient := bybSpot;
    1:
      Bybit.BybitClient := bybLinear;
    2:
      Bybit.BybitClient := bybInverse;
    3:
      Bybit.BybitClient := bybOption;
  end;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := WSClient.Specifications.RFC6455;
end;

procedure TfrmWebSocketClient.txtBybitAPIKeyChange(Sender: TObject);
begin
  Bybit.Bybit.ApiKey := txtBybitAPIKey.Text;
  DoServerBybit(PageControl8.ActivePageIndex);
end;

procedure TfrmWebSocketClient.txtBybitAPISecretChange(Sender: TObject);
begin
  Bybit.Bybit.ApiSecret := txtBybitAPISecret.Text;
  DoServerBybit(PageControl8.ActivePageIndex);
end;

procedure TfrmWebSocketClient.DoClear;
begin
  Bybit.Client := nil;
end;

procedure TfrmWebSocketClient.btnBybitSubscribeInsuranceClick(Sender: TObject);
begin
  Bybit.SubscribeInsurance;
end;

procedure TfrmWebSocketClient.btnBybitUnSubscribeInsuranceClick
  (Sender: TObject);
begin
  Bybit.UnSubscribeInsurance;
end;

procedure TfrmWebSocketClient.btnBybitGetFeeRateClick(Sender: TObject);
begin
  DoLog(Bybit.REST_API.GetFeeRate);
end;

procedure TfrmWebSocketClient.btnBybitGetCoinInfoClick(Sender: TObject);
begin
  DoLog(Bybit.REST_API.GetCoinInfo);
end;

procedure TfrmWebSocketClient.btnBybitGetDepositAddressClick(Sender: TObject);
begin
  DoLog(Bybit.REST_API.GetDepositAddress('BTC'));
end;

```

