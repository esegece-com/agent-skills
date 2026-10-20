# TsgcChartSeries_Volume - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/BinanceLive** demo: the interface `uses` clause, the `TsgcChartSeries_Volume` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Volume](../reference/api/TsgcChartSeries_Volume.md)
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

    serVolume: TsgcChartSeries_Volume;

```

