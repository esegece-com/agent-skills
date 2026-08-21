# TsgcWSAPI_OKX - Example

Extracted from `uOKX.pas` in the **05.Crypto/12.OKX** demo: the interface `uses` clause, the `TsgcWSAPI_OKX` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_OKX](../reference/api/TsgcWSAPI_OKX.md)
Source demo: `05.Crypto/12.OKX` (file `uOKX.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_OKX;

    OKX: TsgcWSAPI_OKX;

procedure TfrmWebSocketClient.btnOkxSubscribeAccountClick(Sender: TObject);
begin
  OKX.SubscribeAccount;
end;

procedure TfrmWebSocketClient.btnOkxSubscribeInstrumentsClick(Sender: TObject);
begin
  OKX.SubscribeInstruments;
end;

procedure TfrmWebSocketClient.btnOkxSubscribeTickerClick(Sender: TObject);
begin
  OKX.SubscribeTicker(txtOkxInstId.Text);
end;

procedure TfrmWebSocketClient.btnOkxUnSubscribeInstrumentsClick
  (Sender: TObject);
begin
  OKX.UnSubscribeInstruments;
end;

procedure TfrmWebSocketClient.btnOkxUnSubscribeTickerClick(Sender: TObject);
begin
  OKX.UnSubscribeTicker(txtOkxInstId.Text);
end;

procedure TfrmWebSocketClient.btnOkxUnSubscribeCandlesticksClick
  (Sender: TObject);
begin
  OKX.UnSubscribeCandlestick(txtOkxInstId.Text);
end;

procedure TfrmWebSocketClient.btnOkxSubscribeCandlesticksClick(Sender: TObject);
begin
  OKX.SubscribeCandlestick(txtOkxInstId.Text);
end;

procedure TfrmWebSocketClient.btnOkxSubscribeTradeOrdersClick(Sender: TObject);
begin
  OKX.SubscribeTrades(txtOkxInstId.Text);
end;

procedure TfrmWebSocketClient.btnOkxUnSubscribeTradeOrdersClick
  (Sender: TObject);
begin
  OKX.UnSubscribeTrades(txtOkxInstId.Text);
end;

procedure TfrmWebSocketClient.btnOkxUnSubscribeOrderBookClick(Sender: TObject);
begin
  OKX.UnSubscribeOrderBook(txtOkxInstId.Text);
end;

procedure TfrmWebSocketClient.btnOkxSubscribeOrderBookClick(Sender: TObject);
begin
  OKX.SubscribeOrderBook(txtOkxInstId.Text);
end;

procedure TfrmWebSocketClient.btnOkxSubscribeOrdersClick(Sender: TObject);
begin
  OKX.SubscribeOrders;
end;

procedure TfrmWebSocketClient.btnOkxSubscribeStatusClick(Sender: TObject);
begin
  OKX.SubscribeStatus;
end;

procedure TfrmWebSocketClient.btnOkxUnSubscribeAccountClick(Sender: TObject);
begin
  OKX.UnSubscribeAccount;
end;

procedure TfrmWebSocketClient.btnOkxUnSubscribeOrdersClick(Sender: TObject);
begin
  OKX.UnSubscribeOrders;
end;

procedure TfrmWebSocketClient.btnOkxUnSubscribeStatusClick(Sender: TObject);
begin
  OKX.UnSubscribeStatus;
end;

procedure TfrmWebSocketClient.cboOkxMarketOrderClick(Sender: TObject);
var
  vFS: TFormatSettings;
begin
  vFS.DecimalSeparator := '.';
  vFS.ThousandSeparator := ',';

  case cboOkxMarketSide.itemIndex of
    0:
      OKX.PlaceMarketOrder(okxosBuy, txtOkxInstId.Text,
        StrToFloat(txtOkxMarketSize.Text, vFS));
    1:
      OKX.PlaceMarketOrder(okxosSell, txtOkxInstId.Text,
        StrToFloat(txtOkxMarketSize.Text, vFS));
  end;
end;

procedure TfrmWebSocketClient.cboOkxLimitOrderClick(Sender: TObject);
var
  vFS: TFormatSettings;
begin
  vFS.DecimalSeparator := '.';
  vFS.ThousandSeparator := ',';

  case cboOkxLimitSide.itemIndex of
    0:
      OKX.PlaceLimitOrder(okxosBuy, txtOkxInstId.Text,
        StrToFloat(txtOkxLimitSize.Text, vFS),
        StrToFloat(txtOkxLimitSize.Text, vFS));
    1:
      OKX.PlaceLimitOrder(okxosSell, txtOkxInstId.Text,
        StrToFloat(txtOkxLimitSize.Text, vFS),
        StrToFloat(txtOkxLimitSize.Text, vFS));
  end;
end;

procedure TfrmWebSocketClient.chkOkxIsDemoClick(Sender: TObject);
begin
  OKX.OKX.IsDemo := chkOkxIsDemo.Checked;
  DoServerOKX;
end;

procedure TfrmWebSocketClient.chkOkxIsPrivateClick(Sender: TObject);
begin
  OKX.OKX.IsPrivate := chkOkxIsPrivate.Checked;
  DoServerOKX;
end;

procedure TfrmWebSocketClient.DoServerOKX;
begin
  DoClear;
  OKX.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := WSClient.Specifications.RFC6455;

  txtOkxInstId.Text := 'BTC-USDT';
end;

procedure TfrmWebSocketClient.OKXConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.OKXDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.OKXOKXConnect(Sender: TObject;
  aMessage, aCode, aRawMessage: string);
begin
  DoLog('#connected OKX');
end;

procedure TfrmWebSocketClient.OKXOKXError(Sender: TObject;
  aCode, aMessage, aRawMessage: string);
begin
  DoLog('#error: ' + aMessage);
end;

procedure TfrmWebSocketClient.OKXOKXMessage(Sender: TObject;
  aType, aRawMessage: string);
begin
  DoLog(aRawMessage);
end;

procedure TfrmWebSocketClient.OKXOKXSubscribed(Sender: TObject;
  aChannel, aInstId, aRawMessage: string);
begin
  DoLog('#subscribed: ' + aChannel + ' ' + aInstId);
end;

procedure TfrmWebSocketClient.OKXOKXUnsubscribed(Sender: TObject;
  aChannel, aInstId, aRawMessage: string);
begin
  DoLog('#unsubscribed: ' + aChannel + ' ' + aInstId);
end;

procedure TfrmWebSocketClient.txtOkxApiKeyChange(Sender: TObject);
begin
  OKX.OKX.ApiKey := txtOkxApiKey.Text;
end;

procedure TfrmWebSocketClient.txtOkxApiSecretChange(Sender: TObject);
begin
  OKX.OKX.ApiSecret := txtOkxApiSecret.Text;
end;

procedure TfrmWebSocketClient.txtOkxPassphraseChange(Sender: TObject);
begin
  OKX.OKX.Passphrase := txtOkxPassphrase.Text;
end;

procedure TfrmWebSocketClient.DoClear;
begin
  OKX.Client := nil;
end;

procedure TfrmWebSocketClient.btnOKXSubscribeAllTradesClick(Sender: TObject);
begin
  OKX.SubscribeAllTrades(txtOkxInstId.Text);
end;

procedure TfrmWebSocketClient.btnOKXUnSubscribeAllTradesClick(Sender: TObject);
begin
  OKX.UnSubscribeAllTrades(txtOkxInstId.Text);
end;

procedure TfrmWebSocketClient.btnOKXSubscribeFillsClick(Sender: TObject);
begin
  OKX.SubscribeFills;
end;

procedure TfrmWebSocketClient.btnOKXUnSubscribeFillsClick(Sender: TObject);
begin
  OKX.UnSubscribeFills;
end;

```

