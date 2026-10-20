# TsgcVCLChart - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/BinanceLive** demo: the interface `uses` clause, the `TsgcVCLChart` instance declarations and the routines that use them.

API reference: [TsgcVCLChart](../reference/api/TsgcVCLChart.md)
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

    VCLChart: TsgcVCLChart;
    VCLTrades: TsgcVCLChart;

procedure TFormMain.tmrSnapshotTimer(Sender: TObject);
begin
  // ... first tick, the form is shown: load the history and connect
  if FSnapshotStart = 0 then
  begin
    FSnapshotStart := GetTickCount;
    DoConnect;
    Exit;
  end;
  // ... save once some trades arrived (aggregated: some 5 second candles),
  // or after 30 seconds (aggregated: 60 seconds) anyway
  if (not FAggregated and (serTrades.Buffer.Count >= 100) and
    (VCLChart.FrameCount >= 3)) or
    (FAggregated and (serCandles.OHLCBuffer.Count >= 8) and
    (VCLChart.FrameCount >= 3)) or
    (not FAggregated and (GetTickCount - FSnapshotStart > 30000)) or
    (GetTickCount - FSnapshotStart > 60000) then
  begin
    tmrSnapshot.Enabled := False;
    VCLChart.SaveToPNG(FSnapshotFile);
    VCLTrades.SaveToPNG(ChangeFileExt(FSnapshotFile, '') + '_trades.png');
    Close;
  end;
end;

```

