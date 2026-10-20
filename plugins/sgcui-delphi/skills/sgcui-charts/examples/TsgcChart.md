# TsgcChart - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/BinanceLive** demo: the interface `uses` clause, the `TsgcChart` instance declarations and the routines that use them.

API reference: [TsgcChart](../reference/api/TsgcChart.md)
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

    Chart: TsgcChart;
    ChartTrades: TsgcChart;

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

```

