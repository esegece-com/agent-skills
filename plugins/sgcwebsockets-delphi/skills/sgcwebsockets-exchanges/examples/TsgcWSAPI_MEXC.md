# TsgcWSAPI_MEXC - Example

Extracted from `uMEXC.pas` in the **05.Crypto/15.MEXC** demo: the interface `uses` clause, the `TsgcWSAPI_MEXC` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_MEXC](../reference/api/TsgcWSAPI_MEXC.md)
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

    MEXC: TsgcWSAPI_MEXC;

procedure TfrmWebSocketClient.btnMEXC_SubscribeAccountDealsClick(Sender:
    TObject);
begin
  MEXC.SubscribeAccountDeals;
end;

procedure TfrmWebSocketClient.btnMEXC_SubscribeAccountOrdersClick(Sender:
    TObject);
begin
  MEXC.SubscribeAccountOrders;
end;

procedure TfrmWebSocketClient.btnMEXC_SubscribeAccountUpdateClick(Sender:
    TObject);
begin
  MEXC.SubscribeAccountUpdate;
end;

procedure TfrmWebSocketClient.btnMEXC_SubscribeKLineClick(Sender: TObject);
begin
  MEXC.SubscribeKLine(txtMEXCSymbol.Text);
end;

procedure TfrmWebSocketClient.btnMEXC_SubscribeTradeClick(Sender: TObject);
begin
  MEXC.SubscribeTrade(txtMEXCSymbol.Text);
end;

procedure TfrmWebSocketClient.btnMEXC_UnSubscribeAccountDealsClick(Sender:
    TObject);
begin
  MEXC.UnSubscribeAccountDeals;
end;

procedure TfrmWebSocketClient.btnMEXC_UnSubscribeAccountOrdersClick(Sender:
    TObject);
begin
  MEXC.UnSubscribeAccountOrders;
end;

procedure TfrmWebSocketClient.btnMEXC_UnSubscribeAccountUpdateClick(Sender:
    TObject);
begin
  MEXC.UnSubscribeAccountUpdate;
end;

procedure TfrmWebSocketClient.btnMEXC_UnSubscribeKLineClick(Sender: TObject);
begin
  MEXC.UnSubscribeKLine(txtMEXCSymbol.Text);
end;

procedure TfrmWebSocketClient.btnMEXC_UnSubscribeTradeClick(Sender: TObject);
begin
  MEXC.UnSubscribeTrade(txtMEXCSymbol.Text);
end;

procedure TfrmWebSocketClient.btnMEXCSpotExchangeInformationClick(
  Sender: TObject);
begin
  DoLog(LeftStr(MEXC.REST_API.GetExchangeInformation, 2000));
end;

procedure TfrmWebSocketClient.btnMEXCSpotOrderBookClick(Sender: TObject);
begin
  DoLog(MEXC.REST_API.GetOrderBook(txtMEXCSymbol.Text));
end;

procedure TfrmWebSocketClient.btnMEXCSpotTradesClick(Sender: TObject);
begin
  DoLog(MEXC.REST_API.GetTrades(txtMEXCSymbol.Text));
end;

procedure TfrmWebSocketClient.btnMEXCSpotKlinesClick(Sender: TObject);
begin
  DoLog(MEXC.REST_API.GetKlines(txtMEXCSymbol.Text, '1m'));
end;

procedure TfrmWebSocketClient.btnMEXCSpotAccountInformationClick(
  Sender: TObject);
begin
  DoLog(MEXC.REST_API.GetAccountInformation);
end;

procedure TfrmWebSocketClient.btnMEXCSpotOpenOrdersClick(Sender: TObject);
begin
  DoLog(MEXC.REST_API.GetOpenOrders(txtMEXCSymbol.Text));
end;

procedure TfrmWebSocketClient.btnMEXCGetTradeFeeClick(Sender: TObject);
begin
  DoLog(MEXC.REST_API.GetTradeFee(txtMEXCSymbol.Text));
end;

procedure TfrmWebSocketClient.btnMEXCGetDepositHistoryClick(Sender: TObject);
begin
  DoLog(MEXC.REST_API.GetDepositHistory);
end;

procedure TfrmWebSocketClient.chkMEXC_UserStreamClick(Sender: TObject);
begin
  MEXC.MEXCUserDataStreams.UserStream := chkMEXC_UserStream.Checked;
end;

procedure TfrmWebSocketClient.DoServerMEXC;
begin
  DoClear;
  MEXC.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := WSClient.Specifications.RFC6455;

  txtMEXCSymbol.Text := 'BTCUSDT';
end;

procedure TfrmWebSocketClient.MEXCConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.MEXCDisconnect(Connection: TsgcWSConnection;
    Code: Integer);
begin
  DoLog('#disconnected');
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

procedure TfrmWebSocketClient.MEXCMEXCException(Sender: TObject; const E:
    Exception);
begin
  DoLog('#exception: ' + E.Message);
end;

procedure TfrmWebSocketClient.MEXCMEXCMarketStream(Sender: TObject; const
    aMessage: TsgcMEXCSpotProtoMessage; const aStream: TMemoryStream);
var
  i: Integer;
begin
  case aMessage.MessageType of
    sgcmxspmtTrade:
      begin
        for i := 0 to aMessage.Trade.PublicDeals.DealsList.Count - 1 do
        begin
          DoLog('TRADE: ' + TsgcMEXCDealItem(aMessage.Trade.PublicDeals.DealsList[i]).Price);
        end;
      end;
    sgcmxspmtKLine:
      begin
        DoLog('KLINE: ' + aMessage.KLine.PublicSpotKline.ClosingPrice);
      end;
  end;
end;

procedure TfrmWebSocketClient.MEXCMEXCResponse(Sender: TObject; const aId,
    aCode: Int64; const aMessage: string);
begin
  DoLog(aMessage);
end;

procedure TfrmWebSocketClient.MEXCMEXCUserDataStream(Sender: TObject; const
    aChannel, aRawMessage: string);
begin
  DoLog(aRawMessage);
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

