# TsgcWSAPI_Cex - Example

Extracted from `uCex.pas` in the **05.Crypto/04.Cex** demo: the interface `uses` clause, the `TsgcWSAPI_Cex` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Cex](../reference/api/TsgcWSAPI_Cex.md)
Source demo: `05.Crypto/04.Cex` (file `uCex.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_Cex;

    CEX: TsgcWSAPI_Cex;

procedure TfrmWebSocketClient.btnCexSubscribeTickersClick(Sender: TObject);
begin
  CEX.SubscribeTickers;
end;

procedure TfrmWebSocketClient.btnCexAuthenticateClick(Sender: TObject);
begin
  CEX.Cex.ApiKey := txtCexApiKey.Text;
  CEX.Cex.ApiSecret := txtCexApiSecret.Text;
  CEX.Authenticate;
end;

procedure TfrmWebSocketClient.btnCexGetBalanceClick(Sender: TObject);
begin
  CEX.GetBalance;
end;

procedure TfrmWebSocketClient.btnCexGetTickerClick(Sender: TObject);
begin
  CEX.GetTicker(txtCexSymbol1.Text, txtCexSymbol2.Text);
end;

procedure TfrmWebSocketClient.btnCexSubscribeChartsClick(Sender: TObject);
begin
  CEX.SubscribeChart(TsgcWSCexPeriods(cboCexPeriods.itemIndex),
    txtCexSymbol1.Text, txtCexSymbol2.Text);
end;

procedure TfrmWebSocketClient.btnCexSubscribeOrderBookClick(Sender: TObject);
begin
  CEX.SubscribeOrderBook(txtCexSymbol1.Text, txtCexSymbol2.Text);
end;

procedure TfrmWebSocketClient.btnCexUnsubscribeOrderBookClick(Sender: TObject);
begin
  CEX.UnSubscribeOrderBook(txtCexSymbol1.Text, txtCexSymbol2.Text);
end;

procedure TfrmWebSocketClient.btnCexUnSubscribeTickersClick(Sender: TObject);
begin
  CEX.UnSubscribeTickers;
end;

procedure TfrmWebSocketClient.btnCexGetOpenOrdersClick(Sender: TObject);
begin
  CEX.GetOpenOrders(txtCexSymbol1.Text, txtCexSymbol2.Text);
end;

procedure TfrmWebSocketClient.btnCexGetArchivedOrdersClick(Sender: TObject);
begin
  CEX.GetArchivedOrders(txtCexSymbol1.Text, txtCexSymbol2.Text);
end;

procedure TfrmWebSocketClient.btnCexGetOpenPositionsClick(Sender: TObject);
begin
  CEX.GetOpenPositions(txtCexSymbol1.Text, txtCexSymbol2.Text);
end;

procedure TfrmWebSocketClient.CEXCexAuthenticated(Sender: TObject);
begin
  DoLog('#authenticated');
end;

procedure TfrmWebSocketClient.CEXCexConnect(Sender: TObject);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.CEXCexDisconnect(Sender: TObject);
begin
  DoLog('#disconnected from CEX');
end;

procedure TfrmWebSocketClient.CEXCexDisconnecting(Sender: TObject;
  Reason, Time: string);
begin
  DoLog('#disconnecting from CEX: ' + Reason);
end;

procedure TfrmWebSocketClient.CEXCexError(Sender: TObject; Error: string);
begin
  DoLog('#error: ' + Error);
end;

procedure TfrmWebSocketClient.CEXCexMessage(Sender: TObject;
  Event, Msg: string);
begin
  DoLog(Msg);
end;

procedure TfrmWebSocketClient.CEXCexSubscribed(Sender: TObject;
  Channel: string);
begin
  DoLog('#subscribed: ' + Channel);
end;

procedure TfrmWebSocketClient.CEXDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.DoServerCEX;
begin
  DoClear;
  CEX.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := True;
end;

procedure TfrmWebSocketClient.DoClear;
begin
  CEX.Client := nil;
end;

```

