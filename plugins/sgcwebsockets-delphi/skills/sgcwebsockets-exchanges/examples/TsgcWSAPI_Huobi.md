# TsgcWSAPI_Huobi - Example

Extracted from `uHuobi.pas` in the **05.Crypto/03.Huobi** demo: the interface `uses` clause, the `TsgcWSAPI_Huobi` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Huobi](../reference/api/TsgcWSAPI_Huobi.md)
Source demo: `05.Crypto/03.Huobi` (file `uHuobi.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_Huobi;

    HUOBI: TsgcWSAPI_Huobi;

procedure TfrmWebSocketClient.btnSubscribeHuobiKLineClick(Sender: TObject);
begin
  HUOBI.SubscribeKLine(txtHuobiSymbol.Text,
    TsgcWSHuobiPeriods(cboHuobiPeriods.itemIndex));
end;

procedure TfrmWebSocketClient.btnSubscribeHuobiMarketDepthClick
  (Sender: TObject);
begin
  HUOBI.SubscribeMarketDepth(txtHuobiSymbol.Text,
    TsgcWSHuobiDepths(cboHuobiDepths.itemIndex));
end;

procedure TfrmWebSocketClient.btnSubscribeHuobiMarketDetailClick
  (Sender: TObject);
begin
  HUOBI.SubscribeMarketDetail(txtHuobiSymbol.Text);
end;

procedure TfrmWebSocketClient.btnSubscribeHuobiMarketTickersClick
  (Sender: TObject);
begin
  HUOBI.SubscribeMarketTicker(txtHuobiSymbol.Text);
end;

procedure TfrmWebSocketClient.btnSubscribeHuobiTradeDetailClick
  (Sender: TObject);
begin
  HUOBI.SubscribeTradeDetail(txtHuobiSymbol.Text);
end;

procedure TfrmWebSocketClient.btnUnSubscribeHuobiKLineClick(Sender: TObject);
begin
  HUOBI.UnSubscribeKLine(txtHuobiSymbol.Text,
    TsgcWSHuobiPeriods(cboHuobiPeriods.itemIndex));
end;

procedure TfrmWebSocketClient.btnUnSubscribeHuobiMarketDepthClick
  (Sender: TObject);
begin
  HUOBI.UnSubscribeMarketDepth(txtHuobiSymbol.Text,
    TsgcWSHuobiDepths(cboHuobiDepths.itemIndex));
end;

procedure TfrmWebSocketClient.btnUnSubscribeHuobiMarketDetailClick
  (Sender: TObject);
begin
  HUOBI.UnSubscribeMarketDetail(txtHuobiSymbol.Text);
end;

procedure TfrmWebSocketClient.btnUnSubscribeHuobiMarketTickersClick
  (Sender: TObject);
begin
  HUOBI.UnSubscribeMarketTicker(txtHuobiSymbol.Text);
end;

procedure TfrmWebSocketClient.btnUnSubscribeHuobiTradeDetailClick
  (Sender: TObject);
begin
  HUOBI.UnSubscribeTradeDetail(txtHuobiSymbol.Text);
end;

procedure TfrmWebSocketClient.btnSubscribeHuobiMBPClick(Sender: TObject);
begin
  HUOBI.SubscribeMarketByPrice(txtHuobiSymbol.Text,
    TsgcWSHuobiLevels(cboHuobiMBPLevels.ItemIndex));
end;

procedure TfrmWebSocketClient.btnUnSubscribeHuobiMBPClick(Sender: TObject);
begin
  HUOBI.UnSubscribeMarketByPrice(txtHuobiSymbol.Text,
    TsgcWSHuobiLevels(cboHuobiMBPLevels.ItemIndex));
end;

procedure TfrmWebSocketClient.btnSubscribeHuobiAccountChangeClick
  (Sender: TObject);
begin
  HUOBI.SubscribeAccountChange(cboHuobiAccountMode.ItemIndex);
end;

procedure TfrmWebSocketClient.btnUnSubscribeHuobiAccountChangeClick
  (Sender: TObject);
begin
  HUOBI.UnSubscribeAccountChange(cboHuobiAccountMode.ItemIndex);
end;

procedure TfrmWebSocketClient.btnSubscribeHuobiOrderUpdatesClick
  (Sender: TObject);
begin
  // ... a private channel: it is requested on the connection the component
  // ... keeps to the account endpoint, while the market data keeps flowing on
  // ... the connection assigned to the component
  HUOBI.SubscribeOrderUpdates(txtHuobiSymbol.Text);
end;

procedure TfrmWebSocketClient.btnUnSubscribeHuobiOrderUpdatesClick
  (Sender: TObject);
begin
  HUOBI.UnSubscribeOrderUpdates(txtHuobiSymbol.Text);
end;

procedure TfrmWebSocketClient.btnSubscribeHuobiTradeClearingClick
  (Sender: TObject);
begin
  HUOBI.SubscribeTradeClearing(txtHuobiSymbol.Text,
    cboHuobiTradeClearingMode.ItemIndex);
end;

procedure TfrmWebSocketClient.btnUnSubscribeHuobiTradeClearingClick
  (Sender: TObject);
begin
  HUOBI.UnSubscribeTradeClearing(txtHuobiSymbol.Text,
    cboHuobiTradeClearingMode.ItemIndex);
end;

procedure TfrmWebSocketClient.DoServerHUOBI;
begin
  DoClear;
  HUOBI.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := True;
end;

procedure TfrmWebSocketClient.HUOBIConnect(Connection: TsgcWSConnection);
begin
  // ... the connection of the component is the one which serves the public
  // ... market data, the private one is opened by the component itself
  DoLog(CS_HUOBI_LEG_PUBLIC + '#connected');
end;

procedure TfrmWebSocketClient.HUOBIDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog(CS_HUOBI_LEG_PUBLIC + '#disconnected');
end;

procedure TfrmWebSocketClient.HUOBIHuobiError(Sender: TObject;
  Id, Code, Msg, Ts: string);
begin
  // ... a private channel requested without credentials is reported here, the
  // ... component no longer writes a frame nobody will answer
  if Code = CS_HUOBI_ERROR_PRIVATE then
    DoLog(CS_HUOBI_LEG_PRIVATE + '#error: ' + Code + ' ' + Msg)
  else
    DoLog('#error: ' + Code + ' ' + Msg);
end;

procedure TfrmWebSocketClient.HUOBIHuobiSubscribed(Sender: TObject;
  Topic, Ts: string);
begin
  DoLog(DoGetLegByTopic(Topic) + '#subscribed: ' + Topic);
end;

procedure TfrmWebSocketClient.HUOBIHuobiUnSubscribed(Sender: TObject;
  Topic, Ts: string);
begin
  DoLog(DoGetLegByTopic(Topic) + '#unsubscribed: ' + Topic);
end;

procedure TfrmWebSocketClient.HUOBIHuobiUpdate(Sender: TObject; Data: string);
begin
  DoLog(DoGetLegByData(Data) + Data);
end;

procedure TfrmWebSocketClient.txtHuobiApiKeyChange(Sender: TObject);
begin
  HUOBI.Huobi.ApiKey := txtHuobiApiKey.Text;
  DoServerHUOBI;
end;

procedure TfrmWebSocketClient.txtHuobiApiSecretChange(Sender: TObject);
begin
  HUOBI.Huobi.ApiSecret := txtHuobiApiSecret.Text;
end;

procedure TfrmWebSocketClient.DoClear;
begin
  HUOBI.Client := nil;
end;

procedure TfrmWebSocketClient.DoBeforeConnect;
begin
  // ... only one Active is started here. The component opens the connection to
  // ... the private account endpoint by itself, and only when it has the
  // ... credentials to authenticate it
  if HUOBI.Huobi.ApiKey <> '' then
    DoLog(CS_HUOBI_LEG_PRIVATE +
      '#credentials set, the component opens a second connection to the account endpoint')
  else
    DoLog(CS_HUOBI_LEG_PUBLIC +
      '#no credentials, only the market data endpoint is connected');
end;

```

