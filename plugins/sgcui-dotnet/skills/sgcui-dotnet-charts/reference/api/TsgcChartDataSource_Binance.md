# TsgcChartDataSource_Binance

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcChartDataSource_Binance (unit sgcChartsWS_DataSource_Binance)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSAPI_Binance API { get; set; }` | `TsgcWSAPI_Binance` |
| `bool Active { get; set; }` | `bool` |
| `TsgcChartAggregator Aggregator { get; set; }` | `TsgcChartAggregator` |
| `TsgcChartBuffer Buffer { get; set; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) |
| `bool ClosedOnly { get; set; }` | `bool` |
| `TsgcWSBinanceChartIntervals Interval { get; set; }` | `TsgcWSBinanceChartIntervals` |
| `TsgcChartDataMapping Mapping { get; set; }` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) |
| `TsgcChartOHLCBuffer OHLCBuffer { get; set; }` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) |
| `TsgcChartBeforeAppendEvent OnBeforeAppend { get; set; }` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) |
| `TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC { get; set; }` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) |
| `TsgcChartNotifyEvent OnDataChanged { get; set; }` | [TsgcChartNotifyEvent](../types/TsgcChartNotifyEvent.md) |
| `TsgcChartBinanceTradeEvent OnTrade { get; set; }` | [TsgcChartBinanceTradeEvent](../types/TsgcChartBinanceTradeEvent.md) |
| `TsgcChartSeries Series { get; set; }` | [TsgcChartSeries](../types/TsgcChartSeries.md) |
| `TsgcChartBinanceStream Stream { get; set; }` | [TsgcChartBinanceStream](../types/TsgcChartBinanceStream.md) |
| `string Symbol { get; set; }` | `string` |
| `int Throttle { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Dispose()` | `void` |
| `void EndUpdate()` | `void` |
| `bool ProcessMessage(string aText)` | `bool` |
| `int Subscribe()` | `int` |
| `int Unsubscribe()` | `int` |

