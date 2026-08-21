# TsgcWSAPI_Bitmex - Example

Extracted from `uBitmex.pas` in the **05.Crypto/06.Bitmex** demo: the interface `uses` clause, the `TsgcWSAPI_Bitmex` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Bitmex](../reference/api/TsgcWSAPI_Bitmex.md)
Source demo: `05.Crypto/06.Bitmex` (file `uBitmex.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_Bitmex, sgcHTTP_API_Bitmex;

    BITMEX: TsgcWSAPI_Bitmex;

procedure TfrmWebSocketClient.BITMEXBitmexAuthenticated(Sender: TObject);
begin
  DoLog('#Bitmex Authenticated');
end;

procedure TfrmWebSocketClient.BITMEXBitmexConnect(Sender: TObject;
  const aMessage: string);
begin
  DoLog('#Bitmex Connected: ' + aMessage);
end;

procedure TfrmWebSocketClient.BITMEXBitmexError(Sender: TObject;
  const aMessage: string);
begin
  DoLog('Bitmex Error: ' + aMessage);
end;

procedure TfrmWebSocketClient.BITMEXBitmexMessage(Sender: TObject;
  const aTopic: TwsBitmexTopics; const aMessage: string);
begin
  DoLog('Bitmex Message: ' + aMessage);
end;

procedure TfrmWebSocketClient.BITMEXBitmexSubscribed(Sender: TObject;
  const aChannel: string);
begin
  DoLog('Bitmex Subscribed: ' + aChannel);
end;

procedure TfrmWebSocketClient.BITMEXBitmexUnsubscribed(Sender: TObject;
  const aChannel: string);
begin
  DoLog('Bitmex Unsubscribed: ' + aChannel);
end;

procedure TfrmWebSocketClient.BITMEXConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.BITMEXDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.btnBitmexSubscribeClick(Sender: TObject);
begin
  BITMEX.Subscribe(TwsBitmexTopics(cboBitmexTopics.itemIndex),
    txtBitmexSymbol.Text);
end;

procedure TfrmWebSocketClient.btnBitmexUnsubscribeClick(Sender: TObject);
begin
  BITMEX.Unsubscribe(TwsBitmexTopics(cboBitmexTopics.itemIndex),
    txtBitmexSymbol.Text);
end;

procedure TfrmWebSocketClient.btnBitmexAuthenticateClick(Sender: TObject);
begin
  BITMEX.BITMEX.ApiKey := txtBitmexApiKey.Text;
  BITMEX.BITMEX.ApiSecret := txtBitmexApiSecret.Text;
  BITMEX.Authenticate;
end;

procedure TfrmWebSocketClient.btnBitmexCancelAllOrdersClick(Sender: TObject);
begin
  DoLog(BITMEX.REST_API.CancelAllOrders(txtBitmexSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBitmexGetExecutionsClick(Sender: TObject);
begin
  DoLog(BITMEX.REST_API.GetExecutions);
end;

procedure TfrmWebSocketClient.btnBitmexGetInstrumentClick(Sender: TObject);
begin
  DoLog(BITMEX.REST_API.GetInstruments(txtBitmexSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBitmexGetOrderBookClick(Sender: TObject);
begin
  DoLog(BITMEX.REST_API.GetOrderBook(txtBitmexSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBitmexGetOrdersClick(Sender: TObject);
begin
  DoLog(BITMEX.REST_API.GetOrders(txtBitmexSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBitmexGetPositionClick(Sender: TObject);
begin
  DoLog(BITMEX.REST_API.GetPosition);
end;

procedure TfrmWebSocketClient.btnBitmexGetQuoteClick(Sender: TObject);
begin
  DoLog(BITMEX.REST_API.GetQuotes(txtBitmexSymbol.Text));
end;

procedure TfrmWebSocketClient.cboBitmexLimitOrderClick(Sender: TObject);
var
  vSide: TsgcHTTPBitmexOrderSide;
  vFS: TFormatSettings;
begin
  vFS.DecimalSeparator := '.';
  vFS.ThousandSeparator := ',';

  if cboBitmexLimitOrderSide.itemIndex = 0 then
    vSide := bmosBuy
  else
    vSide := bmosSell;

  DoLog(BITMEX.REST_API.PlaceLimitOrder(vSide, txtBitmexSymbol.Text,
    StrToFloat(txtBitmexLimitOrderSize.Text, vFS),
    StrToFloat(txtBitmexLimitOrderPrice.Text, vFS)));
end;

procedure TfrmWebSocketClient.cboBitmexMarketOrderClick(Sender: TObject);
var
  vSide: TsgcHTTPBitmexOrderSide;
  vFS: TFormatSettings;
begin
  vFS.DecimalSeparator := '.';
  vFS.ThousandSeparator := ',';

  if cboBitmexMarketOrderSide.itemIndex = 0 then
    vSide := bmosBuy
  else
    vSide := bmosSell;

  DoLog(BITMEX.REST_API.PlaceMarketOrder(vSide, txtBitmexSymbol.Text,
    StrToFloat(txtBitmexMarketOrderSize.Text, vFS)));
end;

procedure TfrmWebSocketClient.btnBitmexGetFundingClick(Sender: TObject);
begin
  DoLog(BITMEX.REST_API.GetFunding(txtBitmexSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBitmexGetInsuranceClick(Sender: TObject);
begin
  DoLog(BITMEX.REST_API.GetInsurance);
end;

procedure TfrmWebSocketClient.btnBitmexGetUserWalletClick(Sender: TObject);
begin
  DoLog(BITMEX.REST_API.GetUserWallet);
end;

procedure TfrmWebSocketClient.btnBitmexGetUserMarginClick(Sender: TObject);
begin
  DoLog(BITMEX.REST_API.GetUserMargin);
end;

procedure TfrmWebSocketClient.btnBitmexCancelAllAfterClick(Sender: TObject);
begin
  BITMEX.CancelAllAfter(60000);
end;

procedure TfrmWebSocketClient.chkBitmexTestNetClick(Sender: TObject);
begin
  BITMEX.BITMEX.TestNet := chkBitmexTestNet.Checked;

  tabBITMEXShow(nil);
end;

procedure TfrmWebSocketClient.DoServerBITMEX;
begin
  DoClear;
  BITMEX.Client := WSClient;
  if BITMEX.BITMEX.ApiKey = '' then
    BITMEX.BITMEX.ApiKey := txtBitmexApiKey.Text;
  if BITMEX.BITMEX.ApiSecret = '' then
    BITMEX.BITMEX.ApiSecret := txtBitmexApiSecret.Text;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := True;
end;

procedure TfrmWebSocketClient.txtBitmexApiKeyChange(Sender: TObject);
begin
  BITMEX.BITMEX.ApiKey := txtBitmexApiKey.Text;
end;

procedure TfrmWebSocketClient.txtBitmexApiSecretChange(Sender: TObject);
begin
  BITMEX.BITMEX.ApiSecret := txtBitmexApiSecret.Text;
end;

procedure TfrmWebSocketClient.DoClear;
begin
  BITMEX.Client := nil;
end;

```

