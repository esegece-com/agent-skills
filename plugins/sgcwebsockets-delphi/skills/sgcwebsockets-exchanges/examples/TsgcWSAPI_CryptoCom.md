# TsgcWSAPI_CryptoCom - Example

Extracted from `uCryptoCom.pas` in the **05.Crypto/19.CryptoCom** demo: the interface `uses` clause, the `TsgcWSAPI_CryptoCom` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_CryptoCom](../reference/api/TsgcWSAPI_CryptoCom.md)
Source demo: `05.Crypto/19.CryptoCom` (file `uCryptoCom.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_CryptoCom, sgcHTTP_API_CryptoCom;

    CryptoCom: TsgcWSAPI_CryptoCom;

procedure TfrmWebSocketClient.FormCreate(Sender: TObject);
begin
  CryptoCom.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
end;

procedure TfrmWebSocketClient.btnCryptoComSubscribeTickerClick(Sender: TObject);
begin
  CryptoCom.SubscribeTicker(txtCryptoComInstrument.Text);
end;

procedure TfrmWebSocketClient.btnCryptoComUnSubscribeTickerClick(Sender: TObject);
begin
  CryptoCom.UnSubscribeTicker(txtCryptoComInstrument.Text);
end;

procedure TfrmWebSocketClient.btnCryptoComSubscribeTradeClick(Sender: TObject);
begin
  CryptoCom.SubscribeTrade(txtCryptoComInstrument.Text);
end;

procedure TfrmWebSocketClient.btnCryptoComUnSubscribeTradeClick(Sender: TObject);
begin
  CryptoCom.UnSubscribeTrade(txtCryptoComInstrument.Text);
end;

procedure TfrmWebSocketClient.btnCryptoComSubscribeCandlestickClick(Sender: TObject);
begin
  CryptoCom.SubscribeCandlestick(txtCryptoComInstrument.Text);
end;

procedure TfrmWebSocketClient.btnCryptoComUnSubscribeCandlestickClick(Sender: TObject);
begin
  CryptoCom.UnSubscribeCandlestick(txtCryptoComInstrument.Text);
end;

procedure TfrmWebSocketClient.btnCryptoComSubscribeBookClick(Sender: TObject);
begin
  CryptoCom.SubscribeBook(txtCryptoComInstrument.Text);
end;

procedure TfrmWebSocketClient.btnCryptoComUnSubscribeBookClick(Sender: TObject);
begin
  CryptoCom.UnSubscribeBook(txtCryptoComInstrument.Text);
end;

procedure TfrmWebSocketClient.btnCryptoComSubscribeOrdersClick(Sender: TObject);
begin
  CryptoCom.SubscribeOrders(txtCryptoComInstrument.Text);
end;

procedure TfrmWebSocketClient.btnCryptoComUnSubscribeOrdersClick(Sender: TObject);
begin
  CryptoCom.UnSubscribeOrders(txtCryptoComInstrument.Text);
end;

procedure TfrmWebSocketClient.btnCryptoComSubscribeUserTradesClick(Sender: TObject);
begin
  CryptoCom.SubscribeUserTrades(txtCryptoComInstrument.Text);
end;

procedure TfrmWebSocketClient.btnCryptoComUnSubscribeUserTradesClick(Sender: TObject);
begin
  CryptoCom.UnSubscribeUserTrades(txtCryptoComInstrument.Text);
end;

procedure TfrmWebSocketClient.btnCryptoComSubscribeBalanceClick(Sender: TObject);
begin
  CryptoCom.SubscribeBalance;
end;

procedure TfrmWebSocketClient.btnCryptoComUnSubscribeBalanceClick(Sender: TObject);
begin
  CryptoCom.UnSubscribeBalance;
end;

procedure TfrmWebSocketClient.btnCryptoComPingClick(Sender: TObject);
begin
  CryptoCom.Ping;
end;

procedure TfrmWebSocketClient.btnCryptoComInitializeClick(Sender: TObject);
begin
  CryptoCom.Initialize;
end;

procedure TfrmWebSocketClient.btnCryptoComRESTGetInstrumentsClick(Sender: TObject);
begin
  DoLog(CryptoCom.REST_API.GetInstruments);
end;

procedure TfrmWebSocketClient.btnCryptoComRESTGetTickerClick(Sender: TObject);
begin
  DoLog(CryptoCom.REST_API.GetTicker(txtCryptoComInstrument.Text));
end;

procedure TfrmWebSocketClient.btnCryptoComRESTOrderBookClick(Sender: TObject);
begin
  DoLog(CryptoCom.REST_API.GetOrderBook(txtCryptoComInstrument.Text));
end;

procedure TfrmWebSocketClient.btnCryptoComRESTGetTradesClick(Sender: TObject);
begin
  DoLog(CryptoCom.REST_API.GetTrades(txtCryptoComInstrument.Text));
end;

procedure TfrmWebSocketClient.btnCryptoComRESTGetAccountSummaryClick(Sender: TObject);
begin
  DoLog(CryptoCom.REST_API.GetAccountSummary);
end;

procedure TfrmWebSocketClient.CryptoComConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.CryptoComDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.CryptoComCryptoComAuthentication(Sender: TObject;
  aSuccess: Boolean; const aError, aRawMessage: string);
begin
  if aSuccess then
    DoLog('#CryptoCom Authenticated')
  else
    DoLog('#CryptoCom Authenticated error: ' + aError);
end;

procedure TfrmWebSocketClient.CryptoComCryptoComSubscribe(Sender: TObject;
  const aId: Integer; const aRawMessage: string);
begin
  DoLog('#CryptoCom subscribe ok ' + IntToStr(aId));
end;

procedure TfrmWebSocketClient.CryptoComCryptoComUnSubscribe(Sender: TObject;
  const aId: Integer; const aRawMessage: string);
begin
  DoLog('#CryptoCom unsubscribe ok ' + IntToStr(aId));
end;

procedure TfrmWebSocketClient.CryptoComCryptoComData(Sender: TObject;
  const aData: string);
begin
  DoLog(aData);
end;

procedure TfrmWebSocketClient.CryptoComCryptoComError(Sender: TObject;
  aErrorCode: Integer; const aErrorMessage, aRawMessage: string);
begin
  DoLog('#CryptoCom Error: ' + aErrorMessage);
end;

procedure TfrmWebSocketClient.txtCryptoComAPIKeyChange(Sender: TObject);
begin
  CryptoCom.CryptoCom.ApiKey := txtCryptoComAPIKey.Text;
  DoServerCryptoCom;
end;

procedure TfrmWebSocketClient.txtCryptoComAPISecretChange(Sender: TObject);
begin
  CryptoCom.CryptoCom.ApiSecret := txtCryptoComAPISecret.Text;
  DoServerCryptoCom;
end;

procedure TfrmWebSocketClient.DoServerCryptoCom;
begin
  DoClear;
  CryptoCom.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := WSClient.Specifications.RFC6455;
end;

procedure TfrmWebSocketClient.DoClear;
begin
  CryptoCom.Client := nil;
end;

```

