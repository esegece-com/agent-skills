# TsgcChartDataSource_SSE

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcChartDataSource_SSE (unit sgcChartsWS_DataSource_SSE)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcChartsWS_DataSource_SSE

Chart data source fed by an sgcWebSockets HTTP client's Server-Sent Events stream. The component descends from TsgcChartDataSource and inherits **Buffer**, **OHLCBuffer**, **Mapping**, **Throttle** and the before-append and data-changed events. See Bridge Overview for how the handler chaining works.

Each SSE event's data is read as JSON through **Mapping**. An event split across more than one stream chunk is buffered internally until it is complete.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Installs or removes the hook on **Client**. |
| `TsgcChartBuffer Buffer { get; set; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | |
| `TsgcHTTP1Client Client { get; set; }` | `TsgcHTTP1Client` | The HTTP client whose `OnSSEMessage` is hooked. |
| `TsgcChartDataMapping Mapping { get; set; }` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) | |
| `TsgcChartOHLCBuffer OHLCBuffer { get; set; }` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | |
| `TsgcChartBeforeAppendEvent OnBeforeAppend { get; set; }` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) | |
| `TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC { get; set; }` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) | |
| `TsgcChartNotifyEvent OnDataChanged { get; set; }` | [TsgcChartNotifyEvent](../types/TsgcChartNotifyEvent.md) | |
| `TsgcSSEClient SSEClient { get; set; }` | `TsgcSSEClient` | |
| `TsgcChartSeries Series { get; set; }` | [TsgcChartSeries](../types/TsgcChartSeries.md) | |
| `int Throttle { get; set; }` | `int` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void BeginUpdate()` | `void` | |
| `void Clear()` | `void` | |
| `void Dispose()` | `void` | |
| `void EndUpdate()` | `void` | |
| `int ProcessChunk(string aText)` | `int` | Charts the complete events of one stream chunk, as if it came from **Client**. An incomplete event waits for the next chunk. Returns the number of events whose data was valid JSON. |
| `bool ProcessEvent(TsgcSSEEvent aEvent)` | `bool` | |
| `void ResetStream()` | `void` | Drops a buffered incomplete event. |

