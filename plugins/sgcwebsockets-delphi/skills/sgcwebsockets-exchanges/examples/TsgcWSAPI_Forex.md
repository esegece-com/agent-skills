# TsgcWSAPI_Forex - Example

Extracted from `FsgcForexDemo.pas` in the **05.Crypto/22.Forex** demo: the interface `uses` clause, the `TsgcWSAPI_Forex` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Forex](../reference/api/TsgcWSAPI_Forex.md)
Source demo: `05.Crypto/22.Forex` (file `FsgcForexDemo.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ComCtrls, ExtCtrls, StrUtils, IniFiles,
  // sgc
  sgcWebSocket, sgcWebSocket_Classes,
  sgcWebSocket_API_Forex, sgcHTTP_API_Forex, sgcWebSocket_APIs,
  sgcLightstreamer, sgcBase_Classes, sgcSocket_Classes, sgcTCP_Classes,
  sgcWebSocket_Classes_Indy, sgcWebSocket_Client_Base, sgcWebSocket_Client,
  sgcLightStreamer_Classes, sgcLightstreamer_Frames;

    Forex: TsgcWSAPI_Forex;

procedure TfrmForexDemo.btnConnectClick(Sender: TObject);
begin
  FConnectCount := 0;
  SaveCredentialsToIni;
  try
    // populate Credentials from the UI, then drive the full Connect flow on
    // the facade: REST LogOn + account lookup + streaming socket + subscriptions.
    Forex.Credentials.UserName := Trim(edtUserName.Text);
    Forex.Credentials.Password := edtPassword.Text;
    Forex.Credentials.AppKey := Trim(edtAppKey.Text);
    Forex.AutoReconnect := chkAutoReconnect.Checked;
    LogMain('Connecting to Forex.com ...');
    Forex.Connect;
    lblClientAccountId.Caption := IntToStr(Forex.ClientAccountId);
    lblTradingAccountId.Caption := IntToStr(Forex.TradingAccountId);
    LogMain('REST LogOn OK. SessionToken acquired. Opening streaming socket...');
  except
    on E: Exception do
      LogMain('LogOn failed: ' + E.Message);
  end;
end;

procedure TfrmForexDemo.btnDisconnectClick(Sender: TObject);
begin
  try
    Forex.Disconnect;
    LogMain('Disconnect requested.');
  except
    on E: Exception do
      LogMain('[ERR] ' + E.Message);
  end;
end;

procedure TfrmForexDemo.btnPingClick(Sender: TObject);
var
  vResponse: string;
begin
  LogMain('Pinging ' + 'https://ciapi.cityindex.com/TradingAPI/ ...');
  try
    vResponse := Forex.REST_API.Ping;
    LogMain('[OK] Ping response: ' + Trim(vResponse));
  except
    on E: Exception do
      LogMain('[ERR] Ping failed: ' + E.ClassName + ': ' + E.Message);
  end;
end;

procedure TfrmForexDemo.btnListOpenPositionsClick(Sender: TObject);
begin
  try
    LogREST('GET open positions ...');
    memoREST.Lines.Add(Forex.REST_API.ListOpenPositions
      (Forex.TradingAccountId));
  except
    on E: Exception do
      LogREST('[ERR] ' + E.Message);
  end;
end;

procedure TfrmForexDemo.btnListActiveStopLimitClick(Sender: TObject);
begin
  try
    LogREST('GET active stop/limit orders ...');
    memoREST.Lines.Add(Forex.REST_API.ListActiveStopLimitOrders
      (Forex.TradingAccountId));
  except
    on E: Exception do
      LogREST('[ERR] ' + E.Message);
  end;
end;

procedure TfrmForexDemo.btnSearchMarketClick(Sender: TObject);
var
  vJson, vId, vName: string;
  vPos, vIdTag, vIdColon, vIdEnd: Integer;
  vNameTag, vNameColon, vNameQuote, vNameEnd: Integer;
  oItem: TListItem;
const
  CS_IDTAG = '"MarketId"';
  CS_NAMETAG = '"Name"';
begin
  try
    LogREST('Full search with tags: ' + edtSearchTerm.Text);
    vJson := Forex.REST_API.FullSearchWithTags(Trim(edtSearchTerm.Text), 20);
    memoREST.Lines.Add(vJson);

    lvSearch.Items.BeginUpdate;
    try
      lvSearch.Items.Clear;
      // lightweight scan for MarketId / Name pairs so the user can click a row
      vPos := 1;
      while vPos > 0 do
      begin
        vIdTag := PosEx(CS_IDTAG, vJson, vPos);
        if vIdTag = 0 then
          Break;
        vIdColon := PosEx(':', vJson, vIdTag);
        if vIdColon = 0 then
          Break;
        vIdEnd := PosEx(',', vJson, vIdColon);
        if vIdEnd = 0 then
          Break;
        vId := Trim(Copy(vJson, vIdColon + 1, vIdEnd - vIdColon - 1));

        vNameTag := PosEx(CS_NAMETAG, vJson, vIdEnd);
        if vNameTag = 0 then
          Break;
        vNameColon := PosEx(':', vJson, vNameTag);
        if vNameColon = 0 then
          Break;
        vNameQuote := PosEx('"', vJson, vNameColon + 1);
        if vNameQuote = 0 then
          Break;
        vNameEnd := PosEx('"', vJson, vNameQuote + 1);
        if vNameEnd = 0 then
          Break;
        vName := Copy(vJson, vNameQuote + 1, vNameEnd - vNameQuote - 1);

        oItem := lvSearch.Items.Add;
        oItem.Caption := vId;
        oItem.SubItems.Add(vName);

        vPos := vNameEnd + 1;
      end;
    finally
      lvSearch.Items.EndUpdate;
    end;
    LogREST('Parsed ' + IntToStr(lvSearch.Items.Count) + ' markets.');
  except
    on E: Exception do
      LogREST('[ERR] ' + E.Message);
  end;
end;

procedure TfrmForexDemo.btnNewTradeOrderClick(Sender: TObject);
var
  vMarketId: Int64;
  vResponse: string;
begin
  try
    vMarketId := GetSelectedMarketId;
    if vMarketId = 0 then
    begin
      LogREST('[ERR] pick a MarketId first (Search + click row).');
      Exit;
    end;
    LogREST(Format('NewTradeOrder market=%d qty=%s dir=%s',
      [vMarketId, edtMktQty.Text, cboMktDir.Text]));
    vResponse := Forex.NewTradeOrder(vMarketId, Forex.TradingAccountId,
      cboMktDir.Text, FloatFromEdit(edtMktQty), FloatFromEdit(edtMktBid),
      FloatFromEdit(edtMktOffer), lblMktAuditId.Caption);
    memoREST.Lines.Add(vResponse);
  except
    on E: Exception do
      LogREST('[ERR] ' + E.Message);
  end;
end;

function ForexDirectionFromText(const aText: string): TsgcForexDirection;
var
  vT: string;
begin
  vT := UpperCase(Trim(aText));
  if vT = 'BUY' then
    Result := fdBuy
  else if vT = 'SELL' then
    Result := fdSell
  else
    Result := fdNone;
end;

function ForexApplicabilityFromText(const aText: string)
  : TsgcForexApplicability;
var
  vT: string;
begin
  vT := UpperCase(Trim(aText));
  if vT = 'GTC' then
    Result := faGTC
  else if vT = 'GTD' then
    Result := faGTD
  else if vT = 'GFD' then
    Result := faGFD
  else
    Result := faNone;
end;

procedure TfrmForexDemo.btnNewStopLimitClick(Sender: TObject);
var
  vMarketId: Int64;
  vResponse: string;
  oOrder: TsgcHTTPForexStopLimitOrder;
begin
  try
    vMarketId := GetSelectedMarketId;
    if vMarketId = 0 then
    begin
      LogREST('[ERR] pick a MarketId first (Search + click row).');
      Exit;
    end;
    oOrder := TsgcHTTPForexStopLimitOrder.Create;
    try
      oOrder.MarketId := vMarketId;
      oOrder.TradingAccountId := Forex.TradingAccountId;
      oOrder.Direction := ForexDirectionFromText(cboSlDir.Text);
      oOrder.Quantity := FloatFromEdit(edtSlQty);
      oOrder.BidPrice := FloatFromEdit(edtSlBid);
      oOrder.OfferPrice := FloatFromEdit(edtSlOffer);
      oOrder.TriggerPrice := FloatFromEdit(edtSlTrigger);
      oOrder.Applicability := ForexApplicabilityFromText(cboSlApplic.Text);
      oOrder.AuditId := lblMktAuditId.Caption;
      LogREST(Format('NewStopLimitOrder market=%d qty=%.2f dir=%s trigger=%.5f',
        [vMarketId, oOrder.Quantity, cboSlDir.Text, oOrder.TriggerPrice]));
      vResponse := Forex.NewStopLimitOrder(oOrder);
      memoREST.Lines.Add(vResponse);
    finally
      oOrder.Free;
    end;
  except
    on E: Exception do
      LogREST('[ERR] ' + E.Message);
  end;
end;

procedure TfrmForexDemo.btnCancelOrderClick(Sender: TObject);
var
  vOrderId, vMarketId: Int64;
begin
  try
    vOrderId := StrToInt64Def(Trim(edtCancelOrderId.Text), 0);
    vMarketId := GetSelectedMarketId;
    if vOrderId = 0 then
    begin
      LogREST('[ERR] OrderId required.');
      Exit;
    end;
    LogREST(Format('CancelOrder OrderId=%d Market=%d', [vOrderId, vMarketId]));
    memoREST.Lines.Add(Forex.CancelOrder(vOrderId, Forex.TradingAccountId,
      vMarketId));
  except
    on E: Exception do
      LogREST('[ERR] ' + E.Message);
  end;
end;

{ ... truncated, see the full demo at 05.Crypto/22.Forex/FsgcForexDemo.pas }
```

