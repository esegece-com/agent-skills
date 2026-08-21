# TsgcWSAPI_GateIO - Example

Extracted from `uGateIO.pas` in the **05.Crypto/17.GateIO** demo: the interface `uses` clause, the `TsgcWSAPI_GateIO` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_GateIO](../reference/api/TsgcWSAPI_GateIO.md)
Source demo: `05.Crypto/17.GateIO` (file `uGateIO.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_GateIO, sgcHTTP_API_GateIO;

    GateIO: TsgcWSAPI_GateIO;

procedure TfrmWebSocketClient.FormCreate(Sender: TObject);
begin
  GateIO.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
end;

procedure TfrmWebSocketClient.btnGateIOSubscribeTickerClick(Sender: TObject);
begin
  GateIO.SubscribeTicker(txtGateIOSymbol.Text);
end;

procedure TfrmWebSocketClient.btnGateIOUnSubscribeTickerClick(Sender: TObject);
begin
  GateIO.UnSubscribeTicker(txtGateIOSymbol.Text);
end;

procedure TfrmWebSocketClient.btnGateIOSubscribeTradesClick(Sender: TObject);
begin
  GateIO.SubscribeTrades(txtGateIOSymbol.Text);
end;

procedure TfrmWebSocketClient.btnGateIOUnSubscribeTradesClick(Sender: TObject);
begin
  GateIO.UnSubscribeTrades(txtGateIOSymbol.Text);
end;

procedure TfrmWebSocketClient.btnGateIOSubscribeCandlesticksClick
  (Sender: TObject);
begin
  GateIO.SubscribeCandlesticks(txtGateIOSymbol.Text);
end;

procedure TfrmWebSocketClient.btnGateIOUnSubscribeCandlesticksClick
  (Sender: TObject);
begin
  GateIO.UnSubscribeCandlesticks(txtGateIOSymbol.Text);
end;

procedure TfrmWebSocketClient.btnGateIOSubscribeOrderBookClick
  (Sender: TObject);
begin
  GateIO.SubscribeOrderBook(txtGateIOSymbol.Text);
end;

procedure TfrmWebSocketClient.btnGateIOUnSubscribeOrderBookClick
  (Sender: TObject);
begin
  GateIO.UnSubscribeOrderBook(txtGateIOSymbol.Text);
end;

procedure TfrmWebSocketClient.btnGateIOSubscribeOrdersClick(Sender: TObject);
begin
  GateIO.SubscribeOrders(txtGateIOSymbol.Text);
end;

procedure TfrmWebSocketClient.btnGateIOUnSubscribeOrdersClick(Sender: TObject);
begin
  GateIO.UnSubscribeOrders(txtGateIOSymbol.Text);
end;

procedure TfrmWebSocketClient.btnGateIOSubscribeBalancesClick(Sender: TObject);
begin
  GateIO.SubscribeBalances;
end;

procedure TfrmWebSocketClient.btnGateIOUnSubscribeBalancesClick
  (Sender: TObject);
begin
  GateIO.UnSubscribeBalances;
end;

procedure TfrmWebSocketClient.btnGateIOPingClick(Sender: TObject);
begin
  GateIO.Ping;
end;

procedure TfrmWebSocketClient.btnGateIORESTCurrencyPairsClick(Sender: TObject);
begin
  DoLog(GateIO.REST_API.GetCurrencyPairs);
end;

procedure TfrmWebSocketClient.btnGateIORESTTickersClick(Sender: TObject);
begin
  DoLog(GateIO.REST_API.GetTickers(txtGateIOSymbol.Text));
end;

procedure TfrmWebSocketClient.btnGateIORESTOrderBookClick(Sender: TObject);
begin
  DoLog(GateIO.REST_API.GetOrderBook(txtGateIOSymbol.Text));
end;

procedure TfrmWebSocketClient.btnGateIORESTTradesClick(Sender: TObject);
begin
  DoLog(GateIO.REST_API.GetTrades(txtGateIOSymbol.Text));
end;

procedure TfrmWebSocketClient.btnGateIORESTSpotAccountsClick(Sender: TObject);
begin
  DoLog(GateIO.REST_API.GetSpotAccounts);
end;

procedure TfrmWebSocketClient.GateIOConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.GateIODisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.GateIOGateIOAuthentication(Sender: TObject;
  aSuccess: Boolean; const aError, aRawMessage: string);
begin
  if aSuccess then
    DoLog('#GateIO Authenticated')
  else
    DoLog('#GateIO Authenticated error: ' + aError);
end;

procedure TfrmWebSocketClient.GateIOGateIOSubscribe(Sender: TObject;
  const aChannel: string; aSuccess: Boolean;
  const aError, aRawMessage: string);
begin
  if aSuccess then
    DoLog('#GateIO subscribe ok ' + aChannel)
  else
    DoLog('#GateIO subscribe error ' + aError);
end;

procedure TfrmWebSocketClient.GateIOGateIOUnSubscribe(Sender: TObject;
  const aChannel: string; aSuccess: Boolean;
  const aError, aRawMessage: string);
begin
  if aSuccess then
    DoLog('#GateIO unsubscribe ok ' + aChannel)
  else
    DoLog('#GateIO unsubscribe error ' + aError);
end;

procedure TfrmWebSocketClient.GateIOGateIOData(Sender: TObject;
  const aData: string);
begin
  DoLog(aData);
end;

procedure TfrmWebSocketClient.GateIOGateIOError(Sender: TObject;
  aErrorCode: string; const aErrorMessage, aRawMessage: string);
begin
  DoLog('#GateIO Error: ' + aErrorMessage);
end;

procedure TfrmWebSocketClient.txtGateIOAPIKeyChange(Sender: TObject);
begin
  GateIO.GateIO.ApiKey := txtGateIOAPIKey.Text;
end;

procedure TfrmWebSocketClient.txtGateIOAPISecretChange(Sender: TObject);
begin
  GateIO.GateIO.ApiSecret := txtGateIOAPISecret.Text;
end;

procedure TfrmWebSocketClient.DoClear;
begin
  GateIO.Client := nil;
end;

procedure TfrmWebSocketClient.DoBeforeConnect;
begin
  GateIO.Client := WSClient;
end;

```

