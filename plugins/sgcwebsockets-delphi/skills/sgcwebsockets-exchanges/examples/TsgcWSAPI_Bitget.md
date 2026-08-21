# TsgcWSAPI_Bitget - Example

Extracted from `uBitget.pas` in the **05.Crypto/16.Bitget** demo: the interface `uses` clause, the `TsgcWSAPI_Bitget` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Bitget](../reference/api/TsgcWSAPI_Bitget.md)
Source demo: `05.Crypto/16.Bitget` (file `uBitget.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_Bitget, sgcHTTP_API_Bitget;

    Bitget: TsgcWSAPI_Bitget;

procedure TfrmWebSocketClient.FormCreate(Sender: TObject);
begin
  Bitget.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
end;

procedure TfrmWebSocketClient.btnSubscribeTickerClick(Sender: TObject);
begin
  Bitget.SubscribeTicker(txtBitgetSymbol.Text);
end;

procedure TfrmWebSocketClient.btnUnSubscribeTickerClick(Sender: TObject);
begin
  Bitget.UnSubscribeTicker(txtBitgetSymbol.Text);
end;

procedure TfrmWebSocketClient.btnSubscribeTradeClick(Sender: TObject);
begin
  Bitget.SubscribeTrade(txtBitgetSymbol.Text);
end;

procedure TfrmWebSocketClient.btnUnSubscribeTradeClick(Sender: TObject);
begin
  Bitget.UnSubscribeTrade(txtBitgetSymbol.Text);
end;

procedure TfrmWebSocketClient.btnSubscribeCandleClick(Sender: TObject);
begin
  Bitget.SubscribeCandle(txtBitgetSymbol.Text);
end;

procedure TfrmWebSocketClient.btnUnSubscribeCandleClick(Sender: TObject);
begin
  Bitget.UnSubscribeCandle(txtBitgetSymbol.Text);
end;

procedure TfrmWebSocketClient.btnSubscribeOrderBookClick(Sender: TObject);
begin
  Bitget.SubscribeOrderBook(txtBitgetSymbol.Text);
end;

procedure TfrmWebSocketClient.btnUnSubscribeOrderBookClick(Sender: TObject);
begin
  Bitget.UnSubscribeOrderBook(txtBitgetSymbol.Text);
end;

procedure TfrmWebSocketClient.btnSubscribeOrdersClick(Sender: TObject);
begin
  Bitget.SubscribeOrders(txtBitgetSymbol.Text);
end;

procedure TfrmWebSocketClient.btnUnSubscribeOrdersClick(Sender: TObject);
begin
  Bitget.UnSubscribeOrders(txtBitgetSymbol.Text);
end;

procedure TfrmWebSocketClient.btnSubscribePositionsClick(Sender: TObject);
begin
  Bitget.SubscribePositions(txtBitgetSymbol.Text, 'USDT-FUTURES');
end;

procedure TfrmWebSocketClient.btnUnSubscribePositionsClick(Sender: TObject);
begin
  Bitget.UnSubscribePositions(txtBitgetSymbol.Text, 'USDT-FUTURES');
end;

procedure TfrmWebSocketClient.btnSubscribeAccountClick(Sender: TObject);
begin
  Bitget.SubscribeAccount;
end;

procedure TfrmWebSocketClient.btnUnSubscribeAccountClick(Sender: TObject);
begin
  Bitget.UnSubscribeAccount;
end;

procedure TfrmWebSocketClient.btnBitgetServerTimeClick(Sender: TObject);
begin
  DoLog(Bitget.REST_API.GetServerTime);
end;

procedure TfrmWebSocketClient.btnBitgetTickersClick(Sender: TObject);
begin
  DoLog(Bitget.REST_API.GetTickers('SPOT', txtBitgetSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBitgetOrderBookClick(Sender: TObject);
begin
  DoLog(Bitget.REST_API.GetOrderBook(txtBitgetSymbol.Text));
end;

procedure TfrmWebSocketClient.btnBitgetAccountAssetsClick(Sender: TObject);
begin
  DoLog(Bitget.REST_API.GetAccountAssets);
end;

procedure TfrmWebSocketClient.BitgetBitgetAuthentication(Sender: TObject;
  aSuccess: Boolean; const aError, aRawMessage: string);
begin
  if aSuccess then
    DoLog('#Bitget Authenticated')
  else
    DoLog('#Bitget Authentication error: ' + aError);
end;

procedure TfrmWebSocketClient.BitgetBitgetData(Sender: TObject;
  const aData: string);
begin
  DoLog(aData);
end;

procedure TfrmWebSocketClient.BitgetBitgetError(Sender: TObject;
  aErrorCode: string; const aErrorMessage, aRawMessage: string);
begin
  DoLog('#Bitget Error: ' + aErrorMessage);
end;

procedure TfrmWebSocketClient.BitgetBitgetSubscribe(Sender: TObject;
  aSuccess: Boolean; const aError, aRawMessage: string);
begin
  if aSuccess then
    DoLog('#Bitget subscribe ok')
  else
    DoLog('#Bitget subscribe error: ' + aError);
end;

procedure TfrmWebSocketClient.BitgetBitgetUnSubscribe(Sender: TObject;
  aSuccess: Boolean; const aError, aRawMessage: string);
begin
  if aSuccess then
    DoLog('#Bitget unsubscribe ok')
  else
    DoLog('#Bitget unsubscribe error: ' + aError);
end;

procedure TfrmWebSocketClient.BitgetConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.BitgetDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.txtBitgetAPIKeyChange(Sender: TObject);
begin
  Bitget.Bitget.ApiKey := txtBitgetAPIKey.Text;
end;

procedure TfrmWebSocketClient.txtBitgetAPISecretChange(Sender: TObject);
begin
  Bitget.Bitget.ApiSecret := txtBitgetAPISecret.Text;
end;

procedure TfrmWebSocketClient.DoClear;
begin
  Bitget.Client := nil;
end;

```

