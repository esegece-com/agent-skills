# TsgcWSAPI_Bitfinex - Example

Extracted from `uBitfinex.pas` in the **05.Crypto/21.Bitfinex** demo: the interface `uses` clause, the `TsgcWSAPI_Bitfinex` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_Bitfinex](../reference/api/TsgcWSAPI_Bitfinex.md)
Source demo: `05.Crypto/21.Bitfinex` (file `uBitfinex.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_Bitfinex, sgcWebSocket_Client_Base;

    BITFINEX: TsgcWSAPI_Bitfinex;

procedure TfrmWebSocketClient.BITFINEXConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.BITFINEXDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.BITFINEXMessage(Connection: TsgcWSConnection;
  const Text: string);
begin
  DoLog(Text);
end;

procedure TfrmWebSocketClient.BITFINEXBitfinexConnect(Sender: TObject;
  Version: String);
begin
  DoLog('#bitfinex connected, version: ' + Version);
end;

procedure TfrmWebSocketClient.BITFINEXBitfinexAuth(Sender: TObject;
  Status: String; ChanId, Code: Integer; Msg: String);
begin
  DoLog('#auth status: ' + Status + ' chanId: ' + IntToStr(ChanId) + ' code: ' +
    IntToStr(Code) + ' msg: ' + Msg);
end;

procedure TfrmWebSocketClient.BITFINEXBitfinexUnauth(Sender: TObject;
  Status: String; ChanId: Integer);
begin
  DoLog('#unauth status: ' + Status + ' chanId: ' + IntToStr(ChanId));
end;

procedure TfrmWebSocketClient.BITFINEXBitfinexInfoMsg(Sender: TObject;
  Code, Msg: String);
begin
  DoLog('#info code: ' + Code + ' msg: ' + Msg);
end;

procedure TfrmWebSocketClient.BITFINEXBitfinexSubscribed(Sender: TObject;
  Channel: String; ChanId: Integer; Symbol, Pair, Key: String);
begin
  DoLog('#subscribed channel: ' + Channel + ' chanId: ' + IntToStr(ChanId) +
    ' symbol: ' + Symbol + ' pair: ' + Pair + ' key: ' + Key);
end;

procedure TfrmWebSocketClient.BITFINEXBitfinexUnSubscribed(Sender: TObject;
  Status: String; ChanId: Integer);
begin
  DoLog('#unsubscribed status: ' + Status + ' chanId: ' + IntToStr(ChanId));
end;

procedure TfrmWebSocketClient.BITFINEXBitfinexUpdate(Sender: TObject;
  Data: String);
begin
  DoLog(Data);
end;

procedure TfrmWebSocketClient.BITFINEXBitfinexError(Sender: TObject;
  Status: String; ChanId, Code: Integer);
begin
  DoLog('#error status: ' + Status + ' chanId: ' + IntToStr(ChanId) + ' code: '
    + IntToStr(Code));
end;

procedure TfrmWebSocketClient.btnSubscribeTickerClick(Sender: TObject);
begin
  BITFINEX.SubscribeTicker(txtSymbol.Text);
end;

procedure TfrmWebSocketClient.btnSubscribeTradesClick(Sender: TObject);
begin
  BITFINEX.SubscribeTrades(txtSymbol.Text);
end;

procedure TfrmWebSocketClient.btnSubscribeOrderBookClick(Sender: TObject);
begin
  BITFINEX.SubscribeOrderBook(txtSymbol.Text);
end;

procedure TfrmWebSocketClient.btnSubscribeRawOrderBookClick(Sender: TObject);
begin
  BITFINEX.SubscribeRawOrderBook(txtSymbol.Text);
end;

procedure TfrmWebSocketClient.btnSubscribeCandlesClick(Sender: TObject);
begin
  BITFINEX.SubscribeCandles(txtCandleKey.Text);
end;

procedure TfrmWebSocketClient.btnUnsubscribeClick(Sender: TObject);
var
  vChanId: Integer;
begin
  vChanId := StrToIntDef(txtUnsubChanId.Text, 0);
  BITFINEX.UnSubscribeTicker(vChanId);
end;

procedure TfrmWebSocketClient.btnPingClick(Sender: TObject);
begin
  BITFINEX.Ping;
end;

procedure TfrmWebSocketClient.btnConfigDecStringsClick(Sender: TObject);
begin
  BITFINEX.Configuration(8);
end;

procedure TfrmWebSocketClient.btnConfigTimeStringsClick(Sender: TObject);
begin
  BITFINEX.Configuration(32);
end;

procedure TfrmWebSocketClient.btnConfigSequencingClick(Sender: TObject);
begin
  BITFINEX.Configuration(65536);
end;

procedure TfrmWebSocketClient.btnConfigChecksumClick(Sender: TObject);
begin
  BITFINEX.Configuration(131072);
end;

procedure TfrmWebSocketClient.DoServerBITFINEX;
begin
  DoClear;
  BITFINEX.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
  chkTLS.Checked := WSClient.TLS;
  chkOverWebSocket.Checked := True;
end;

procedure TfrmWebSocketClient.DoClear;
begin
  BITFINEX.Client := nil;
end;

```

