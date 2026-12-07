# TsgcWSAPI_Kraken_V2 - Example

Extracted from `uKraken.pas` in the **05.Crypto/08.Kraken** demo: the interface `uses` clause, the `TsgcWSAPI_Kraken_V2` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Kraken_V2](../reference/api/TsgcWSAPI_Kraken_V2.md)
Source demo: `05.Crypto/08.Kraken` (file `uKraken.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_Kraken, sgcHTTP_API_Kraken;

    KRAKEN_V2: TsgcWSAPI_Kraken_V2;

procedure TfrmWebSocketClient.DoBeforeConnectKraken;
begin
  if PageControlKraken.ActivePage = tabKrakenStocks then
  begin
    if KRAKEN.KRAKEN.Beta then
      WSClient.Host := 'beta-ws.kraken.com'
    else if txtKrakenApiKey.Text <> '' then
      WSClient.Host := 'ws-auth.kraken.com';
  end
  else if PageControlKraken.ActivePage = tabKrakenFutures then
  begin
    if KRAKEN_FUTURES.KRAKEN.Demo then
      WSClient.Host := 'demo-futures.kraken.com'
    else
      WSClient.Host := 'futures.kraken.com';
  end
  else if PageControlKraken.ActivePage = tabKrakenV2 then
  begin
    if KRAKEN_V2.KRAKEN.Beta then
    begin
      if txtKrakenV2ApiKey.Text <> '' then
        WSClient.Host := 'beta-ws-auth.kraken.com'
      else
        WSClient.Host := 'beta-ws.kraken.com';
    end
    else
    begin
      if txtKrakenV2ApiKey.Text <> '' then
        WSClient.Host := 'ws-auth.kraken.com'
      else
        WSClient.Host := 'ws.kraken.com';
    end;
    WSClient.Options.Parameters := '/v2';
  end;
end;

procedure TfrmWebSocketClient.DoServerKRAKENV2;
begin
  DoClear;
  KRAKEN_V2.Client := WSClient;
  KRAKEN_V2.KRAKEN.ApiKey := txtKrakenV2ApiKey.Text;
  KRAKEN_V2.KRAKEN.ApiSecret := txtKrakenV2ApiSecret.Text;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := WSClient.Specifications.RFC6455;
end;

procedure TfrmWebSocketClient.txtKrakenV2ApiKeyChange(Sender: TObject);
begin
  KRAKEN_V2.KRAKEN.ApiKey := txtKrakenV2ApiKey.Text;
end;

procedure TfrmWebSocketClient.txtKrakenV2ApiSecretChange(Sender: TObject);
begin
  KRAKEN_V2.KRAKEN.ApiSecret := txtKrakenV2ApiSecret.Text;
end;

procedure TfrmWebSocketClient.chkKrakenV2BetaClick(Sender: TObject);
begin
  KRAKEN_V2.KRAKEN.Beta := chkKrakenV2Beta.Checked;
  if chkKrakenV2Beta.Checked then
    txtHost.Text := 'beta-ws.kraken.com'
  else
    txtHost.Text := 'ws.kraken.com';
end;

procedure TfrmWebSocketClient.btnKrakenV2SubscribeTickerClick(Sender: TObject);
begin
  KRAKEN_V2.SubscribeTicker([txtKrakenV2Symbol.Text]);
end;

procedure TfrmWebSocketClient.btnKrakenV2UnSubscribeTickerClick
  (Sender: TObject);
begin
  KRAKEN_V2.UnSubscribeTicker([txtKrakenV2Symbol.Text]);
end;

procedure TfrmWebSocketClient.btnKrakenV2SubscribeBookClick(Sender: TObject);
begin
  KRAKEN_V2.SubscribeBook([txtKrakenV2Symbol.Text],
    TsgcWSKrakenDepth(cboKrakenV2Depth.itemIndex));
end;

procedure TfrmWebSocketClient.btnKrakenV2UnSubscribeBookClick(Sender: TObject);
begin
  KRAKEN_V2.UnSubscribeBook([txtKrakenV2Symbol.Text],
    TsgcWSKrakenDepth(cboKrakenV2Depth.itemIndex));
end;

procedure TfrmWebSocketClient.btnKrakenV2SubscribeLevel3Click(Sender: TObject);
begin
  KRAKEN_V2.SubscribeLevel3([txtKrakenV2Symbol.Text],
    TsgcWSKrakenDepth(cboKrakenV2Depth.itemIndex));
end;

procedure TfrmWebSocketClient.btnKrakenV2UnSubscribeLevel3Click
  (Sender: TObject);
begin
  KRAKEN_V2.UnSubscribeLevel3([txtKrakenV2Symbol.Text],
    TsgcWSKrakenDepth(cboKrakenV2Depth.itemIndex));
end;

procedure TfrmWebSocketClient.btnKrakenV2SubscribeOHLCClick(Sender: TObject);
begin
  KRAKEN_V2.SubscribeOHLC([txtKrakenV2Symbol.Text],
    TsgcWSKrakenInterval(cboKrakenV2Interval.itemIndex));
end;

procedure TfrmWebSocketClient.btnKrakenV2UnSubscribeOHLCClick(Sender: TObject);
begin
  KRAKEN_V2.UnSubscribeOHLC([txtKrakenV2Symbol.Text],
    TsgcWSKrakenInterval(cboKrakenV2Interval.itemIndex));
end;

procedure TfrmWebSocketClient.btnKrakenV2SubscribeTradeClick(Sender: TObject);
begin
  KRAKEN_V2.SubscribeTrade([txtKrakenV2Symbol.Text]);
end;

procedure TfrmWebSocketClient.btnKrakenV2UnSubscribeTradeClick(Sender: TObject);
begin
  KRAKEN_V2.UnSubscribeTrade([txtKrakenV2Symbol.Text]);
end;

procedure TfrmWebSocketClient.btnKrakenV2SubscribeInstrumentClick
  (Sender: TObject);
begin
  KRAKEN_V2.SubscribeInstrument;
end;

procedure TfrmWebSocketClient.btnKrakenV2UnSubscribeInstrumentClick
  (Sender: TObject);
begin
  KRAKEN_V2.UnSubscribeInstrument;
end;

procedure TfrmWebSocketClient.btnKrakenV2SubscribeExecutionsClick
  (Sender: TObject);
begin
  KRAKEN_V2.SubscribeExecutions(chkKrakenV2Snapshot.Checked);
end;

procedure TfrmWebSocketClient.btnKrakenV2UnSubscribeExecutionsClick
  (Sender: TObject);
begin
  KRAKEN_V2.UnSubscribeExecutions;
end;

procedure TfrmWebSocketClient.btnKrakenV2SubscribeBalancesClick
  (Sender: TObject);
begin
  KRAKEN_V2.SubscribeBalances(chkKrakenV2Snapshot.Checked);
end;

procedure TfrmWebSocketClient.btnKrakenV2UnSubscribeBalancesClick
  (Sender: TObject);
begin
  KRAKEN_V2.UnSubscribeBalances;
end;

procedure TfrmWebSocketClient.btnKrakenV2AddOrderClick(Sender: TObject);
var
  oOrder: TsgcWSKrakenV2Order;
begin
  oOrder := TsgcWSKrakenV2Order.Create;
  try
    oOrder.Symbol := txtKrakenV2Symbol.Text;
    oOrder.Side := GetKrakenV2OrderSide;
    oOrder.OrderType := GetKrakenV2OrderType;
    oOrder.OrderQty := txtKrakenV2OrderQty.Text;
    oOrder.LimitPrice := txtKrakenV2LimitPrice.Text;
    oOrder.Validate := chkKrakenV2Validate.Checked;

    KRAKEN_V2.AddOrder(oOrder);
  finally
    oOrder.Free;
  end;
end;

procedure TfrmWebSocketClient.btnKrakenV2BatchAddClick(Sender: TObject);
var
  oOrder1: TsgcWSKrakenV2Order;
  oOrder2: TsgcWSKrakenV2Order;
begin
  oOrder1 := TsgcWSKrakenV2Order.Create;
  oOrder2 := TsgcWSKrakenV2Order.Create;
  try
    // ... the symbol is a batch level parameter, it is not set on the orders
    oOrder1.Side := GetKrakenV2OrderSide;
    oOrder1.OrderType := GetKrakenV2OrderType;
    oOrder1.OrderQty := txtKrakenV2OrderQty.Text;
    oOrder1.LimitPrice := txtKrakenV2LimitPrice.Text;
    oOrder1.Validate := chkKrakenV2Validate.Checked;

    oOrder2.Side := GetKrakenV2OrderSide;
    oOrder2.OrderType := GetKrakenV2OrderType;
    oOrder2.OrderQty := txtKrakenV2OrderQty.Text;
    oOrder2.LimitPrice := txtKrakenV2LimitPrice.Text;
    oOrder2.Validate := chkKrakenV2Validate.Checked;

    KRAKEN_V2.BatchAdd(txtKrakenV2Symbol.Text, [oOrder1, oOrder2]);
  finally
    oOrder1.Free;
    oOrder2.Free;
  end;
end;

procedure TfrmWebSocketClient.btnKrakenV2AmendOrderClick(Sender: TObject);
begin
  KRAKEN_V2.AmendOrder(txtKrakenV2OrderId.Text, txtKrakenV2OrderQty.Text,
    txtKrakenV2LimitPrice.Text);
end;

procedure TfrmWebSocketClient.btnKrakenV2EditOrderClick(Sender: TObject);
begin
  KRAKEN_V2.EditOrder(txtKrakenV2OrderId.Text, txtKrakenV2Symbol.Text,
    txtKrakenV2OrderQty.Text, txtKrakenV2LimitPrice.Text);
end;

procedure TfrmWebSocketClient.btnKrakenV2CancelOrderClick(Sender: TObject);
begin
  KRAKEN_V2.CancelOrder([txtKrakenV2OrderId.Text]);
end;

procedure TfrmWebSocketClient.btnKrakenV2BatchCancelClick(Sender: TObject);
begin
  KRAKEN_V2.BatchCancel([txtKrakenV2OrderId.Text]);
end;

procedure TfrmWebSocketClient.btnKrakenV2CancelAllClick(Sender: TObject);
begin
  KRAKEN_V2.CancelAll;
end;

procedure TfrmWebSocketClient.btnKrakenV2CancelAllOrdersAfterClick
  (Sender: TObject);
begin
  KRAKEN_V2.CancelAllOrdersAfter(StrToInt(txtKrakenV2CancelAfter.Text));
end;

procedure TfrmWebSocketClient.KRAKEN_V2Connect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.KRAKEN_V2Disconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.KRAKEN_V2KrakenData(Sender: TObject;
  aData: string);
begin
  DoLog(aData);
end;

{ ... truncated, see the full demo at 05.Crypto/08.Kraken/uKraken.pas }
```

