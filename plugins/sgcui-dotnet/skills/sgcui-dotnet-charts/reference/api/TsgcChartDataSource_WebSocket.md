# TsgcChartDataSource_WebSocket

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcChartDataSource_WebSocket (unit sgcChartsWS_DataSource_WebSocket)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcChartBuffer Buffer { get; set; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) |
| `TsgcWebSocketClient Client { get; set; }` | `TsgcWebSocketClient` |
| `TsgcChartDataMapping Mapping { get; set; }` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) |
| `string MessageFilter { get; set; }` | `string` |
| `TsgcChartOHLCBuffer OHLCBuffer { get; set; }` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) |
| `TsgcChartBeforeAppendEvent OnBeforeAppend { get; set; }` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) |
| `TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC { get; set; }` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) |
| `TsgcChartNotifyEvent OnDataChanged { get; set; }` | [TsgcChartNotifyEvent](../types/TsgcChartNotifyEvent.md) |
| `TsgcChartSeries Series { get; set; }` | [TsgcChartSeries](../types/TsgcChartSeries.md) |
| `int Throttle { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Dispose()` | `void` |
| `void EndUpdate()` | `void` |
| `bool ProcessMessage(string aText)` | `bool` |

