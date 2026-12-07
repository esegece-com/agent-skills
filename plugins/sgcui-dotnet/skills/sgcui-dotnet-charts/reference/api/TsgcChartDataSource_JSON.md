# TsgcChartDataSource_JSON

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartDataSource_JSON (unit sgcCharts_DataSource_JSON)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_DataSource_JSON

Loads chart data from a JSON document. The component descends from TsgcChartDataSource and inherits **Buffer**, **OHLCBuffer**, **Mapping**, **Active**, **Throttle** and the before-append and data-changed events.

**ArrayPath** selects the records; an empty **ArrayPath** is the document root. An array of objects or arrays gives one record per element, an object gives one record. Each record is then read through **Mapping**, exactly as described on TsgcChartDataSource. The loads append to the buffers, so call **Clear** first to replace the data instead of adding to it, and they send one notification at the end. Malformed JSON or a missing **ArrayPath** raise `EsgcChartJSONError`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | |
| `string ArrayPath { get; set; }` | `string` | Path to the array (or object) of records inside the document. Empty means the document root. |
| `TsgcChartBuffer Buffer { get; set; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | |
| `TsgcChartDataMapping Mapping { get; set; }` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) | |
| `TsgcChartOHLCBuffer OHLCBuffer { get; set; }` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | |
| `TsgcChartBeforeAppendEvent OnBeforeAppend { get; set; }` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) | |
| `TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC { get; set; }` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) | |
| `TsgcChartNotifyEvent OnDataChanged { get; set; }` | [TsgcChartNotifyEvent](../types/TsgcChartNotifyEvent.md) | |
| `TsgcChartSeries Series { get; set; }` | [TsgcChartSeries](../types/TsgcChartSeries.md) | |
| `int Throttle { get; set; }` | `int` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void BeginUpdate()` | `void` | |
| `void Clear()` | `void` | |
| `void Dispose()` | `void` | |
| `void EndUpdate()` | `void` | |
| `void LoadFromFile(string aFileName)` | `void` | Loads from a UTF-8 file; a BOM is optional. |
| `void LoadFromStream(Stream aStream)` | `void` | Loads from a stream of UTF-8 text; a BOM is optional. |
| `void LoadFromString(string aJSON)` | `void` | Loads from a JSON string. |

