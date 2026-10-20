# TsgcChartDataSource_Binance - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/BinanceLive** demo: the interface `uses` clause, the `TsgcChartDataSource_Binance` instance declarations and the routines that use them.

API reference: [TsgcChartDataSource_Binance](../reference/api/TsgcChartDataSource_Binance.md)
Source demo: `Charts/Delphi/BinanceLive` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgcWebSockets
  sgcWebSocket_Classes, sgcWebSocket, sgcWebSocket_Types, sgcWebSocket_APIs,
  sgcWebSocket_API_Binance, sgcHTTP_API_Binance,
  // sgcCharts
  sgcCharts_Types, sgcCharts_Axis, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_VCL, sgcUICore_JSON, sgcCharts_DataSource, sgcCharts_Aggregator,
  sgcCharts_Series_Financial, sgcChartsWS_DataSource_Binance;

    dsKLine: TsgcChartDataSource_Binance;
    dsTrade: TsgcChartDataSource_Binance;

procedure TFormMain.FormCreate(Sender: TObject);
var
  oAxis: TsgcChartAxis;
begin
  Chart.Axes.Find('X').AxisType := catDateTime;
  Chart.Axes.Find('Y').Title := 'Price (USDT)';
  // ... two panes: the candles on top, their volume (serVolume) below
  with Chart.Panes.Add do
  begin
    Name := 'Price';
    HeightPercent := 75;
  end;
  with Chart.Panes.Add do
  begin
    Name := 'Volume';
    HeightPercent := 25;
  end;
  Chart.Axes.Find('Y').Pane := 'Price';
  oAxis := Chart.Axes.Add;
  oAxis.Name := 'Volume';
  oAxis.Pane := 'Volume';
  oAxis.Title := 'Volume';
  // ... OnTrade is public, not published: assigned here
  dsTrade.OnTrade := dsTradeTrade;
  ChartTrades.Axes.Find('X').AxisType := catDateTime;
  ChartTrades.Axes.Find('Y').Title := 'Last trade';
  // ... the trades chart shows the last 60 seconds (TimeWindow is in seconds)
  ChartTrades.TimeWindow := 60;
  // ... public market data is served over TLS; SChannel needs no DLLs
  WSClient.TLSOptions.IOHandler := iohSChannel;
  // ... /aggregated: start with the candles built from the trades
  if FindCmdLineSwitch('aggregated', ['/', '-'], True) then
  begin
    cbSource.ItemIndex := 1;
    cbInterval.Enabled := False;
  end;
  FSnapshotFile := ParamAfter('snapshot');
  if FSnapshotFile <> '' then
  begin
    FSnapshotStart := 0;
    tmrSnapshot.Enabled := True;
  end;
end;

procedure TFormMain.DoReadSelection;
begin
  // ... the data source lower-cases the stream name (btcusdt@kline_1m)
  dsKLine.Symbol := cbSymbol.Text;
  dsTrade.Symbol := cbSymbol.Text;
  if cbInterval.ItemIndex = 1 then
    dsKLine.Interval := bci5m
  else
    dsKLine.Interval := bci1m;
  FAggregated := cbSource.ItemIndex = 1;
  // ... with an Aggregator the trades build the candles (volume included)
  if FAggregated then
    dsTrade.Aggregator := Aggregator
  else
    dsTrade.Aggregator := nil;
  if FAggregated then
    serCandles.Title := cbSymbol.Text + ' 5s from trades'
  else
    serCandles.Title := cbSymbol.Text + ' ' + cbInterval.Text;
  serTrades.Title := cbSymbol.Text + ' trades';
end;

procedure TFormMain.DoSubscribe;
begin
  // ... aggregated mode: the trades build the candles, no kline stream
  FKLineSubscribed := not FAggregated;
  if FKLineSubscribed then
    dsKLine.Subscribe;
  dsTrade.Subscribe;
  if FAggregated then
    DoStatus('Streaming ' + cbSymbol.Text +
      ' trades, aggregated into 5 second candles')
  else
    DoStatus('Streaming ' + cbSymbol.Text + ' klines ' + cbInterval.Text +
      ' and trades');
end;

procedure TFormMain.DoUnsubscribe;
begin
  if FKLineSubscribed then
    dsKLine.Unsubscribe;
  FKLineSubscribed := False;
  dsTrade.Unsubscribe;
end;

procedure TFormMain.DoLoadHistory;
var
  oRoot, oItem: TsgcUIJSONNode;
  vInterval: TsgcHTTPBinanceChartIntervals;
  vTime, vOpen, vHigh, vLow, vClose, vVolume: Double;
  i: Integer;
begin
  serCandles.Clear;
  serTrades.Clear;
  // ... the aggregator starts a new candle with the next trade
  Aggregator.Reset;
  // ... Binance has no 5 second klines: aggregated candles start empty
  if FAggregated then
    Exit;
  if dsKLine.Interval = bci5m then
    vInterval := bcih5m
  else
    vInterval := bcih1m;
  // ... [[open time, "open", "high", "low", "close", "volume", ...], ...]
  oRoot := sgcUIJSONParse(Binance.REST_API.GetKLines(UpperCase(dsKLine.Symbol),
    vInterval, 0, 0, CS_HISTORY_CANDLES));
  try
    for i := 0 to oRoot.Count - 1 do
    begin
      oItem := oRoot[i];
      if oItem.Count < 6 then
        Continue;
      if sgcChartStrToFloat(oItem[0].Value, vTime) and
        sgcChartStrToFloat(oItem[1].Value, vOpen) and
        sgcChartStrToFloat(oItem[2].Value, vHigh) and
        sgcChartStrToFloat(oItem[3].Value, vLow) and
        sgcChartStrToFloat(oItem[4].Value, vClose) and
        sgcChartStrToFloat(oItem[5].Value, vVolume) then
        // ... same X as the live kline, so the newest candle is updated in
        // place when the stream sends it
        serCandles.AddOHLC(sgcChartUnixToDateTime(vTime / 1000), vOpen, vHigh,
          vLow, vClose, vVolume);
    end;
  finally
    oRoot.Free;
  end;
end;

procedure TFormMain.dsKLineBeforeAppendOHLC(Sender: TObject;
  var aX, aOpen, aHigh, aLow, aClose, aVolume: Double; var aAccept: Boolean);
begin
  // ... a kline still in flight after switching to aggregated mode must not
  // reach the 5 second candles
  aAccept := not FAggregated;
end;

procedure TFormMain.dsTradeTrade(Sender: TObject; aTime: TDateTime;
  aPrice, aQty: Double);
begin
  // ... aggregated mode: dsTrade feeds the aggregator only, so the trades
  // chart is fed here (aTime is the trade time, UTC)
  if FAggregated then
    serTrades.AddXY(aTime, aPrice);
end;

```

