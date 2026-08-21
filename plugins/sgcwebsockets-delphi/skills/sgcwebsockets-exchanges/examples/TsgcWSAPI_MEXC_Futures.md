# TsgcWSAPI_MEXC_Futures - Example

Extracted from `uMEXC.pas` in the **05.Crypto/15.MEXC** demo: the interface `uses` clause, the `TsgcWSAPI_MEXC_Futures` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_MEXC_Futures](../reference/api/TsgcWSAPI_MEXC_Futures.md)
Source demo: `05.Crypto/15.MEXC` (file `uMEXC.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_MEXC, sgcWebSocket_API_MEXC_Proto,
  sgcHTTP_API_MEXC;

    MEXCFUT: TsgcWSAPI_MEXC_Futures;

procedure TfrmWebSocketClient.btnMEXCFUT_SubscribeDepthClick(Sender: TObject);
begin
  MEXCFUT.SubscribeDepth(txtMEXCSymbol.Text);
end;

procedure TfrmWebSocketClient.btnMEXCFUT_SubscribeKLineClick(Sender: TObject);
begin
  MEXCFUT.SubscribeKLine(txtMEXCSymbol.Text, mexcKlineMin15);
end;

procedure TfrmWebSocketClient.btnMEXCFUT_SubscribeTickerClick(Sender: TObject);
begin
  MEXCFUT.SubscribeTicker(txtMEXCSymbol.Text);
end;

procedure TfrmWebSocketClient.btnMEXCFUT_UnSubscribeDepthClick(Sender: TObject);
begin
  MEXCFUT.UnSubscribeDepth(txtMEXCSymbol.Text);
end;

procedure TfrmWebSocketClient.btnMEXCFUT_UnSubscribeKLineClick(Sender: TObject);
begin
  MEXCFUT.UnSubscribeKLine(txtMEXCSymbol.Text, mexcKlineMin15);
end;

procedure TfrmWebSocketClient.btnMEXCFUT_UnSubscribeTickerClick(Sender: TObject);
begin
  MEXCFUT.UnSubscribeTicker(txtMEXCSymbol.Text);
end;

procedure TfrmWebSocketClient.btnMEXCFuturesDepthClick(Sender: TObject);
begin
  DoLog(MEXCFUT.REST_API.GetDepth(txtMEXCSymbol.Text));
end;

procedure TfrmWebSocketClient.btnMEXCFuturesDealsClick(Sender: TObject);
begin
  DoLog(MEXCFUT.REST_API.GetDeals(txtMEXCSymbol.Text));
end;

procedure TfrmWebSocketClient.btnMEXCFuturesKlinesClick(Sender: TObject);
begin
  DoLog(MEXCFUT.REST_API.GetKlines(txtMEXCSymbol.Text, 'Min15'));
end;

procedure TfrmWebSocketClient.btnMEXCFuturesIndexPriceClick(Sender: TObject);
begin
  DoLog(MEXCFUT.REST_API.GetIndexPrice(txtMEXCSymbol.Text));
end;

procedure TfrmWebSocketClient.btnMEXCFuturesAccountAssetsClick(
  Sender: TObject);
begin
  DoLog(MEXCFUT.REST_API.GetAccountAssets);
end;

procedure TfrmWebSocketClient.btnMEXCFuturesPositionListClick(Sender: TObject);
begin
  DoLog(MEXCFUT.REST_API.GetPositionList);
end;

procedure TfrmWebSocketClient.btnMEXCGetAllTickersClick(Sender: TObject);
begin
  DoLog(LeftStr(MEXCFUT.REST_API.GetAllTickers, 2000));
end;

procedure TfrmWebSocketClient.btnMEXCGetOpenPositionsClick(Sender: TObject);
begin
  DoLog(MEXCFUT.REST_API.GetOpenPositions);
end;

procedure TfrmWebSocketClient.btnMEXCSubscribePersonalOrderClick(
  Sender: TObject);
begin
  MEXCFUT.SubscribePersonalOrder;
end;

procedure TfrmWebSocketClient.DoServerMEXCFUT;
begin
  DoClear;
  MEXCFUT.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := WSClient.Specifications.RFC6455;

  txtMEXCSymbol.Text := 'BTC_USDT';
end;

procedure TfrmWebSocketClient.MEXCFUTConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.MEXCFUTDisconnect(Connection: TsgcWSConnection;
    Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.MEXCFUTMEXCError(Sender: TObject; const aData,
    aRawMessage: string);
begin
  DoLog('#error: ' + aData);
end;

procedure TfrmWebSocketClient.MEXCFUTMEXCLogin(Sender: TObject; const
    aRawMessage: string);
begin
  DoLog('#login MEXC');
end;

procedure TfrmWebSocketClient.MEXCFUTMEXCMessage(Sender: TObject; const
    aChannel, aRawMessage: string);
begin
  DoLog(aRawMessage);
end;

procedure TfrmWebSocketClient.MEXCFUTMEXCSubscribed(Sender: TObject; const
    aChannel, aRawMessage: string);
begin
  DoLog('#subscribed: ' + aChannel);
end;

procedure TfrmWebSocketClient.MEXCFUTMEXCUnsubscribed(Sender: TObject; const
    aChannel, aRawMessage: string);
begin
  DoLog('#unsubscribed: ' + aChannel);
end;

procedure TfrmWebSocketClient.txtMEXCApiKeyChange(Sender: TObject);
begin
  MEXC.MEXCAPI.ApiKey := txtMEXCApiKey.Text;
  MEXCFUT.MEXCAPI.ApiKey := txtMEXCApiKey.Text;
end;

procedure TfrmWebSocketClient.txtMEXCApiSecretChange(Sender: TObject);
begin
  MEXC.MEXCAPI.ApiSecret := txtMEXCApiSecret.Text;
  MEXCFUT.MEXCAPI.ApiSecret := txtMEXCApiSecret.Text;
end;

procedure TfrmWebSocketClient.DoClear;
begin
  MEXC.Client := nil;
  MEXCFUT.Client := nil;
end;

```

