# TsgcWSAPI_ThreeCommas - Example

Extracted from `uThreeCommas.pas` in the **05.Crypto/10.ThreeCommas** demo: the interface `uses` clause, the `TsgcWSAPI_ThreeCommas` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_ThreeCommas](../reference/api/TsgcWSAPI_ThreeCommas.md)
Source demo: `05.Crypto/10.ThreeCommas` (file `uThreeCommas.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_ThreeCommas, sgcHTTP_API_ThreeCommas;

    THREE_COMMAS: TsgcWSAPI_ThreeCommas;

procedure TfrmWebSocketClient.btnThreeComasSubscribeDealsClick(Sender: TObject);
begin
  THREE_COMMAS.SubscribeDeals;
end;

procedure TfrmWebSocketClient.btnThreeComasSubscribeSmartTradesClick
  (Sender: TObject);
begin
  THREE_COMMAS.SubscribeSmartTrades;
end;

procedure TfrmWebSocketClient.btnThreeCommasGetAccountInfoClick
  (Sender: TObject);
begin
  DoLog(THREE_COMMAS.REST_API.GetAccountInfo
    (StrToInt(txtThreeCommasAccountId.Text)));
end;

procedure TfrmWebSocketClient.btnThreeCommasGetAccountsClick(Sender: TObject);
begin
  DoLog(THREE_COMMAS.REST_API.GetAccounts);
end;

procedure TfrmWebSocketClient.btnThreeCommasGetAccountTableDataClick
  (Sender: TObject);
begin
  DoLog(THREE_COMMAS.REST_API.GetAccountTableData
    (StrToInt(txtThreeCommasAccountId.Text)));
end;

procedure TfrmWebSocketClient.btnThreeCommasGetBalancesClick(Sender: TObject);
begin
  DoLog(THREE_COMMAS.REST_API.GetBalances
    (StrToInt(txtThreeCommasAccountId.Text)));
end;

procedure TfrmWebSocketClient.btnThreeCommasGetMarketListClick(Sender: TObject);
begin
  DoLog(THREE_COMMAS.REST_API.GetMarketList);
end;

procedure TfrmWebSocketClient.btnThreeCommasMarketOrderClick(Sender: TObject);
var
  vSide: TsgcHTTPThreeCommasOrderSide;
  vFS: TFormatSettings;
begin
  vFS.DecimalSeparator := '.';
  vFS.ThousandSeparator := ',';

  if cboThreeCommasMarketSide.itemIndex = 0 then
    vSide := os3cBuy
  else
    vSide := os3cSell;

  DoLog(THREE_COMMAS.REST_API.PlaceMarketOrder
    (StrToInt(txtThreeCommasAccountId.Text), vSide, txtThreeCommasPair.Text,
    StrToFloat(txtThreeCommasMarketSize.Text, vFS)));
end;

procedure TfrmWebSocketClient.btnThreeCommasLimitOrderClick(Sender: TObject);
var
  vSide: TsgcHTTPThreeCommasOrderSide;
  vFS: TFormatSettings;
begin
  vFS.DecimalSeparator := '.';
  vFS.ThousandSeparator := ',';

  if cboThreeCommasLimitSide.itemIndex = 0 then
    vSide := os3cBuy
  else
    vSide := os3cSell;

  DoLog(THREE_COMMAS.REST_API.PlaceLimitOrder
    (StrToInt(txtThreeCommasAccountId.Text), vSide, txtThreeCommasPair.Text,
    StrToFloat(txtThreeCommasLimitSize.Text, vFS),
    StrToFloat(txtThreeCommasLimitPrice.Text, vFS)));
end;

procedure TfrmWebSocketClient.btnThreeCommasGetDCABotsClick(Sender: TObject);
begin
  DoLog(THREE_COMMAS.REST_API.GetDCABots);
end;

procedure TfrmWebSocketClient.btnThreeCommasGetDealsClick(Sender: TObject);
begin
  DoLog(THREE_COMMAS.REST_API.GetDeals);
end;

procedure TfrmWebSocketClient.btnThreeCommasGetGridBotsClick(Sender: TObject);
begin
  DoLog(THREE_COMMAS.REST_API.GetGridBots);
end;

procedure TfrmWebSocketClient.btnThreeCommasGetDCABotStatsClick(Sender: TObject);
var
  vBotId: Integer;
begin
  vBotId := StrToIntDef(InputBox('3Commas', 'DCA Bot Id', ''), 0);
  if vBotId > 0 then
    DoLog(THREE_COMMAS.REST_API.GetDCABotStats(vBotId));
end;

procedure TfrmWebSocketClient.DoServer3Commas;
begin
  DoClear;
  THREE_COMMAS.Client := WSClient;

  txtParameters.Text := '/';
  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := WSClient.Specifications.RFC6455;
end;

procedure TfrmWebSocketClient.THREE_COMMASConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.THREE_COMMASDisconnect
  (Connection: TsgcWSConnection; Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.THREE_COMMASThreeCommasConfirmSubscription
  (Sender: TObject; const aChannel, aRawMessage: string);
begin
  DoLog(aRawMessage);
end;

procedure TfrmWebSocketClient.THREE_COMMASThreeCommasConnect(Sender: TObject;
  const aRawMessage: string);
begin
  DoLog('#3Commas connected');
end;

procedure TfrmWebSocketClient.THREE_COMMASThreeCommasHTTPException
  (Sender: TObject; E: Exception);
begin
  DoLog(E.Message);
end;

procedure TfrmWebSocketClient.THREE_COMMASThreeCommasMessage(Sender: TObject;
  const aType, aRawMessage: string);
begin
  DoLog(aRawMessage);
end;

procedure TfrmWebSocketClient.THREE_COMMASThreeCommasPing(Sender: TObject;
  const aRawMessage: string);
begin
  DoLog(aRawMessage);
end;

procedure TfrmWebSocketClient.THREE_COMMASThreeCommasRejectSubscription
  (Sender: TObject; const aChannel, aRawMessage: string);
begin
  DoLog(aRawMessage);
end;

procedure TfrmWebSocketClient.txtThreeCommasApiKeyChange(Sender: TObject);
begin
  THREE_COMMAS.ThreeCommas.ApiKey := txtThreeCommasApiKey.Text;
end;

procedure TfrmWebSocketClient.txtThreeCommasApiSecretChange(Sender: TObject);
begin
  THREE_COMMAS.ThreeCommas.ApiSecret := txtThreeCommasApiSecret.Text;
end;

procedure TfrmWebSocketClient.DoClear;
begin
  THREE_COMMAS.Client := nil;
end;

```

