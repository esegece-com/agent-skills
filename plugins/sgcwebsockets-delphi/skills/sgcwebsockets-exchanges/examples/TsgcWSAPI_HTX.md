# TsgcWSAPI_HTX - Example

Extracted from `uHTX.pas` in the **05.Crypto/20.HTX** demo: the interface `uses` clause, the `TsgcWSAPI_HTX` instance declarations and the routines that use them.

API reference: [TsgcWSAPI_HTX](../reference/api/TsgcWSAPI_HTX.md)
Source demo: `05.Crypto/20.HTX` (file `uHTX.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, ExtCtrls, ComCtrls, StdCtrls, sgcWebSocket_Classes,
  sgcWebSocket_Client, sgcWebSocket, sgcWebSocket_Protocol_Base_Client,
  sgcWebSocket_Protocols, sgcWebSocket_Types, sgcWebSocket_Classes_Indy,
  sgcWebSocket_APIs, sgcBase_Classes, sgcTCP_Classes, sgcHTTP,
  sgcSocket_Classes, sgcWebSocket_API_Huobi, sgcHTTP_API_HTX;

    HTX: TsgcWSAPI_HTX;

procedure TfrmWebSocketClient.FormCreate(Sender: TObject);
begin
  HTX.Client := WSClient;

  txtHost.Text := WSClient.Host;
  txtPort.Text := IntToStr(WSClient.Port);
  txtParameters.Text := WSClient.Options.Parameters;
end;

procedure TfrmWebSocketClient.btnStartClick(Sender: TObject);
begin
  WSClient.Host := txtHost.Text;
  WSClient.Port := StrToInt(txtPort.Text);
  WSClient.Options.Parameters := txtParameters.Text;
  WSClient.TLS := chkTLS.Checked;

  HTX.Huobi.ApiKey := txtHTXAPIKey.Text;
  HTX.Huobi.ApiSecret := txtHTXAPISecret.Text;

  WSClient.Active := True;
  if WSClient.Active then
    pnlClientOptions.Enabled := False;
end;

procedure TfrmWebSocketClient.HTXConnect(Connection: TsgcWSConnection);
begin
  DoLog('#connected');
end;

procedure TfrmWebSocketClient.HTXDisconnect(Connection: TsgcWSConnection;
  Code: Integer);
begin
  DoLog('#disconnected');
end;

procedure TfrmWebSocketClient.HTXHuobiSubscribed(Sender: TObject;
  Topic, Ts: String);
begin
  DoLog('#HTX subscribed: ' + Topic);
end;

procedure TfrmWebSocketClient.HTXHuobiUnSubscribed(Sender: TObject;
  Topic, Ts: String);
begin
  DoLog('#HTX unsubscribed: ' + Topic);
end;

procedure TfrmWebSocketClient.HTXHuobiUpdate(Sender: TObject; Data: String);
begin
  DoLog(Data);
end;

procedure TfrmWebSocketClient.HTXHuobiError(Sender: TObject;
  Id, Code, Msg, Ts: string);
begin
  DoLog('#HTX Error: ' + Code + ' - ' + Msg);
end;

procedure TfrmWebSocketClient.btnHTXSubscribeKLineClick(Sender: TObject);
begin
  HTX.SubscribeKLine(txtHTXSymbol.Text, hup1Min);
end;

procedure TfrmWebSocketClient.btnHTXUnSubscribeKLineClick(Sender: TObject);
begin
  HTX.UnSubscribeKLine(txtHTXSymbol.Text, hup1Min);
end;

procedure TfrmWebSocketClient.btnHTXSubscribeMarketDepthClick(Sender: TObject);
begin
  HTX.SubscribeMarketDepth(txtHTXSymbol.Text, hudStep0);
end;

procedure TfrmWebSocketClient.btnHTXUnSubscribeMarketDepthClick(Sender: TObject);
begin
  HTX.UnSubscribeMarketDepth(txtHTXSymbol.Text, hudStep0);
end;

procedure TfrmWebSocketClient.btnHTXSubscribeTradeDetailClick(Sender: TObject);
begin
  HTX.SubscribeTradeDetail(txtHTXSymbol.Text);
end;

procedure TfrmWebSocketClient.btnHTXUnSubscribeTradeDetailClick(Sender: TObject);
begin
  HTX.UnSubscribeTradeDetail(txtHTXSymbol.Text);
end;

procedure TfrmWebSocketClient.btnHTXSubscribeMarketDetailClick(Sender: TObject);
begin
  HTX.SubscribeMarketDetail(txtHTXSymbol.Text);
end;

procedure TfrmWebSocketClient.btnHTXUnSubscribeMarketDetailClick(Sender: TObject);
begin
  HTX.UnSubscribeMarketDetail(txtHTXSymbol.Text);
end;

procedure TfrmWebSocketClient.btnHTXSubscribeMarketTickerClick(Sender: TObject);
begin
  HTX.SubscribeMarketTicker(txtHTXSymbol.Text);
end;

procedure TfrmWebSocketClient.btnHTXUnSubscribeMarketTickerClick(Sender: TObject);
begin
  HTX.UnSubscribeMarketTicker(txtHTXSymbol.Text);
end;

```

