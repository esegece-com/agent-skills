# TsgcWSAPI_XTB - Example

Extracted from `uXTB.pas` in the **05.Crypto/13.XTB** demo: the interface `uses` clause, the `TsgcWSAPI_XTB` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_XTB](../reference/api/TsgcWSAPI_XTB.md)
Source demo: `05.Crypto/13.XTB` (file `uXTB.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_XTB;

    XTB: TsgcWSAPI_XTB;

procedure TfrmWebSocketClient.btnSubscribeTradesClick(Sender: TObject);
begin
  XTB.SubscribeTrades;
end;

procedure TfrmWebSocketClient.btnUnsubscribeTradesClick(Sender: TObject);
begin
  XTB.UnSubscribeTrades;
end;

procedure TfrmWebSocketClient.btnXTBGetAllSymbolsClick(Sender: TObject);
begin
  XTB.GetAllSymbols;
end;

procedure TfrmWebSocketClient.btnXTBGetCurrentUserDataClick(Sender: TObject);
begin
  XTB.GetCurrentUserData;
end;

procedure TfrmWebSocketClient.btnXTBGetServerTimeClick(Sender: TObject);
begin
  XTB.GetServerTime;
end;

procedure TfrmWebSocketClient.btnXTBGetSymbolClick(Sender: TObject);
begin
  XTB.GetSymbol(txtXTBSymbol.Text);
end;

procedure TfrmWebSocketClient.btnXTBGetTickPricesClick(Sender: TObject);
begin
  XTB.GetTickPrices(txtXTBSymbol.Text, 0, Trunc(Now));
end;

procedure TfrmWebSocketClient.btnXTBGetTradesClick(Sender: TObject);
begin
  XTB.GetTrades;
end;

procedure TfrmWebSocketClient.btnXTBGetTradingHoursClick(Sender: TObject);
begin
  XTB.GetTradingHours(txtXTBSymbol.Text);
end;

procedure TfrmWebSocketClient.btnXTBGetVersionClick(Sender: TObject);
begin
  XTB.GetVersion;
end;

procedure TfrmWebSocketClient.btnXTBLimitOrderClick(Sender: TObject);
var
  vFS: TFormatSettings;
begin
  vFS.DecimalSeparator := '.';
  vFS.ThousandSeparator := ',';

  case cboXTBMarketSide.itemIndex of
    0:
      XTB.TradeTransaction(xtbcBuyLimit, '', IncDay(Now, 1), 0, 0,
        StrToFloat(txtXTBLimitPrice.Text, vFS), 0, txtXTBSymbol.Text, 0,
        xtbtOpen, StrToFloat(txtXTBLimitSize.Text, vFS));
    1:
      XTB.TradeTransaction(xtbcSellLimit, '', IncDay(Now, 1), 0, 0,
        StrToFloat(txtXTBLimitPrice.Text, vFS), 0, txtXTBSymbol.Text, 0,
        xtbtOpen, StrToFloat(txtXTBLimitSize.Text, vFS));
  end;
end;

procedure TfrmWebSocketClient.btnXTBMarketOrderClick(Sender: TObject);
var
  vFS: TFormatSettings;
begin
  vFS.DecimalSeparator := '.';
  vFS.ThousandSeparator := ',';

  case cboXTBMarketSide.itemIndex of
    0:
      XTB.TradeTransaction(xtbcBuy, '', IncDay(Now, 1), 0, 0,
        StrToFloat(txtXTBLimitPrice.Text, vFS), 0, txtXTBSymbol.Text, 0,
        xtbtOpen, StrToFloat(txtXTBMarketSize.Text, vFS));
    1:
      XTB.TradeTransaction(xtbcSell, '', IncDay(Now, 1), 0, 0,
        StrToFloat(txtXTBLimitPrice.Text, vFS), 0, txtXTBSymbol.Text, 0,
        xtbtOpen, StrToFloat(txtXTBMarketSize.Text, vFS));
  end;
end;

procedure TfrmWebSocketClient.btnXTBSubscribeBalanceClick(Sender: TObject);
begin
  XTB.SubscribeBalance;
end;

procedure TfrmWebSocketClient.btnXTBSubscribeCandlesClick(Sender: TObject);
begin
  XTB.SubscribeCandles(txtXTBSymbol.Text);
end;

procedure TfrmWebSocketClient.btnXTBSubscribeTickPricesClick(Sender: TObject);
begin
  XTB.SubscribeTickPrices(txtXTBSymbol.Text);
end;

procedure TfrmWebSocketClient.btnXTBSubscribeTradeStatusClick(Sender: TObject);
begin
  XTB.SubscribeTradeStatus;
end;

procedure TfrmWebSocketClient.btnXTBUnsubscribeBalanceClick(Sender: TObject);
begin
  XTB.UnSubscribeBalance;
end;

procedure TfrmWebSocketClient.btnXTBUnsubscribeCandlesClick(Sender: TObject);
begin
  XTB.UnsubscribeCandles(txtXTBSymbol.Text);
end;

procedure TfrmWebSocketClient.btnXTBUnsubscribeTickPricesClick(Sender: TObject);
begin
  XTB.UnSubscribeTickPrices(txtXTBSymbol.Text);
end;

procedure TfrmWebSocketClient.btnXTBUnsubscribeTradeStatusClick
  (Sender: TObject);
begin
  XTB.UnSubscribeTradeStatus;
end;

procedure TfrmWebSocketClient.chkXTBDemoClick(Sender: TObject);
begin
  XTB.XTB.Demo := chkXTBDemo.Checked;
  DoServerXTB;
end;

procedure TfrmWebSocketClient.DoServerXTB;
begin
  DoClear;
  XTB.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := WSClient.Specifications.RFC6455;
end;

procedure TfrmWebSocketClient.txtXTBPasswordChange(Sender: TObject);
begin
  XTB.XTB.Password := txtXTBPassword.Text;
end;

procedure TfrmWebSocketClient.txtXTBUserChange(Sender: TObject);
begin
  XTB.XTB.User := txtXTBUser.Text;
end;

procedure TfrmWebSocketClient.XTBConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.XTBDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.XTBXTBConnect(Sender: TObject;
  const aStreamSessionId: string);
begin
  DoLog('#connected XTB Broker');
end;

procedure TfrmWebSocketClient.XTBXTBError(Sender: TObject;
  const aCode, aDescription, aRawMessage: string);
begin
  DoLog('#error: [' + aCode + '] ' + aDescription);
end;

procedure TfrmWebSocketClient.XTBXTBMessage(Sender: TObject;
  const aRawMessage: string);
begin
  DoLog(aRawMessage);
end;

procedure TfrmWebSocketClient.DoClear;
begin
  XTB.Client := nil;
end;

```

