# TsgcChartDataSource_CSV

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartDataSource_CSV (unit sgcCharts_DataSource_CSV)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_DataSource_CSV

Loads chart data from CSV text (RFC 4180). The component descends from TsgcChartDataSource and inherits **Buffer**, **OHLCBuffer**, **Mapping**, **Active**, **Throttle** and the before-append and data-changed events.

Fields are separated by **Delimiter**; a field may be quoted with `"`, and a quoted field may hold the delimiter, line breaks and doubled quotes. Lines end with CRLF, LF or CR; empty lines are skipped. When **HasHeader** is True the first record names the columns.

**Mapping** paths select the columns: a header name (case-insensitive) or a 0-based column index. Numbers use **DecimalSeparator** (`.` by default) whatever the locale. A row whose mapped values are missing or not numeric is skipped. The loads append to the buffers (call **Clear** first to replace the data) and send one notification at the end.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | |
| `TsgcChartBuffer Buffer { get; set; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | |
| `char DecimalSeparator { get; set; }` | `char` | Decimal separator used to parse numeric fields, whatever the locale. |
| `char Delimiter { get; set; }` | `char` | Field separator. |
| `bool HasHeader { get; set; }` | `bool` | When True, the first record names the columns and Mapping paths can use those names instead of a column index. |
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
| `void LoadFromString(string aText)` | `void` | Loads from a CSV string. |

