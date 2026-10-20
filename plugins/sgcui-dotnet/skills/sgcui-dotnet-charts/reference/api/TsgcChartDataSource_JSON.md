# TsgcChartDataSource_JSON

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartDataSource_JSON (unit sgcCharts_DataSource_JSON)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `string ArrayPath { get; set; }` | `string` |
| `TsgcChartBuffer Buffer { get; set; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) |
| `TsgcChartDataMapping Mapping { get; set; }` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) |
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
| `void LoadFromFile(string aFileName)` | `void` |
| `void LoadFromStream(Stream aStream)` | `void` |
| `void LoadFromString(string aJSON)` | `void` |

