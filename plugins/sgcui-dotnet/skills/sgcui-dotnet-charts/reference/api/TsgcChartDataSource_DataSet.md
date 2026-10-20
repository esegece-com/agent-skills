# TsgcChartDataSource_DataSet

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartDataSource_DataSet (unit sgcCharts_DataSource_DataSet)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcChartBuffer Buffer { get; set; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) |
| `string CloseField { get; set; }` | `string` |
| `DataTable DataSet { get; set; }` | `DataTable` |
| `string ExtraFields { get; set; }` | `string` |
| `string HighField { get; set; }` | `string` |
| `string LabelField { get; set; }` | `string` |
| `bool Live { get; set; }` | `bool` |
| `string LowField { get; set; }` | `string` |
| `TsgcChartDataMapping Mapping { get; set; }` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) |
| `TsgcChartOHLCBuffer OHLCBuffer { get; set; }` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) |
| `TsgcChartBeforeAppendEvent OnBeforeAppend { get; set; }` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) |
| `TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC { get; set; }` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) |
| `TsgcChartNotifyEvent OnDataChanged { get; set; }` | [TsgcChartNotifyEvent](../types/TsgcChartNotifyEvent.md) |
| `string OpenField { get; set; }` | `string` |
| `TsgcChartSeries Series { get; set; }` | [TsgcChartSeries](../types/TsgcChartSeries.md) |
| `int Throttle { get; set; }` | `int` |
| `string VolumeField { get; set; }` | `string` |
| `string XField { get; set; }` | `string` |
| `string YField { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Dispose()` | `void` |
| `void EndUpdate()` | `void` |
| `void LoadFromDataReader(IDataReader aReader)` | `void` |
| `void LoadFromDataSet()` | `void` |
| `void Refresh()` | `void` |

