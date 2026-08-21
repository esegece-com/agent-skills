# TsgcWSAPI_CexPlus - Example

Extracted from `uCexPlus.pas` in the **05.Crypto/05.CexPlus** demo: the interface `uses` clause, the `TsgcWSAPI_CexPlus` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_CexPlus](../reference/api/TsgcWSAPI_CexPlus.md)
Source demo: `05.Crypto/05.CexPlus` (file `uCexPlus.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_CexPlus;

    CEX_PLUS: TsgcWSAPI_CexPlus;

procedure TfrmWebSocketClient.btnCexPlusAccountStatusClick(Sender: TObject);
begin
  CEX_PLUS.GetAccountStatus;
end;

procedure TfrmWebSocketClient.btnCexPlusCancelAllOrdersClick(Sender: TObject);
begin
  CEX_PLUS.CancelAllOrders;
end;

procedure TfrmWebSocketClient.btnCexPlusSubscribeOrderBookClick
  (Sender: TObject);
begin
  CEX_PLUS.SubscribeOrderBook(txtCexPlusPair.Text);
end;

procedure TfrmWebSocketClient.btnCexPlusSubscribeTradeClick(Sender: TObject);
begin
  CEX_PLUS.SubscribeTrade(txtCexPlusPair.Text);
end;

procedure TfrmWebSocketClient.btnCexPlusUnSubscribeOrderBookClick
  (Sender: TObject);
begin
  CEX_PLUS.UnSubscribeOrderBook(txtCexPlusPair.Text);
end;

procedure TfrmWebSocketClient.btnCexPlusUnSubscribeTradeClick(Sender: TObject);
begin
  CEX_PLUS.UnSubscribeTrade(txtCexPlusPair.Text);
end;

procedure TfrmWebSocketClient.btnCexPlusGetCandlesClick(Sender: TObject);
begin
  CEX_PLUS.GetCandles(txtCexPlusPair.Text, cxpdtBestAsk,
    TsgcWSCexPlusResolution(cboCexPlusResolution.itemIndex),
    IncDay(Now, -1), 0, 1000);
end;

procedure TfrmWebSocketClient.btnCexPlusGetOrdersClick(Sender: TObject);
begin
  CEX_PLUS.GetOrders;
end;

procedure TfrmWebSocketClient.btnCexPlusGetWalletBalanceClick(Sender: TObject);
begin
  CEX_PLUS.GetWalletBalance;
end;

procedure TfrmWebSocketClient.btnCexPlusSubscribeAccountEventsClick(Sender: TObject);
begin
  CEX_PLUS.SubscribeAccountEvents;
end;

procedure TfrmWebSocketClient.btnCexPlusUnSubscribeAccountEventsClick(Sender: TObject);
begin
  CEX_PLUS.UnSubscribeAccountEvents;
end;

procedure TfrmWebSocketClient.CEX_PLUSCexPlusAuthenticated(Sender: TObject);
begin
  DoLog('#authenticated');
end;

procedure TfrmWebSocketClient.CEX_PLUSCexPlusConnect(Sender: TObject);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.CEX_PLUSCexPlusDisconnect(Sender: TObject);
begin
  DoLog('#disconnected from CEX Plus');
end;

procedure TfrmWebSocketClient.CEX_PLUSCexPlusDisconnecting(Sender: TObject;
  Reason, Time: string);
begin
  DoLog('#disconnecting from CEX Plus: ' + Reason);
end;

procedure TfrmWebSocketClient.CEX_PLUSCexPlusError(Sender: TObject;
  Error: string);
begin
  DoLog('#error: ' + Error);
end;

procedure TfrmWebSocketClient.CEX_PLUSCexPlusMessage(Sender: TObject;
  Event, Msg: string);
begin
  DoLog(Msg);
end;

procedure TfrmWebSocketClient.CEX_PLUSCexPlusSubscribed(Sender: TObject;
  Channel: string);
begin
  DoLog('#subscribed: ' + Channel);
end;

procedure TfrmWebSocketClient.CEX_PLUSDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.DoServerCEX_PLUS;
begin
  DoClear;
  CEX_PLUS.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := True;
end;

procedure TfrmWebSocketClient.txtCexPlusApiKeyChange(Sender: TObject);
begin
  CEX_PLUS.CexPlus.ApiKey := txtCexPlusApiKey.Text;
  DoServerCEX_PLUS;
end;

procedure TfrmWebSocketClient.txtCexPlusApiSecretChange(Sender: TObject);
begin
  CEX_PLUS.CexPlus.ApiSecret := txtCexPlusApiSecret.Text;
end;

procedure TfrmWebSocketClient.DoClear;
begin
  CEX_PLUS.Client := nil;
end;

```

