# TsgcChartDataSource_Manual

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartDataSource_Manual (unit sgcCharts_DataSource)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_DataSource

The component descends from TsgcChartDataSource and inherits **Buffer**, **OHLCBuffer**, **Mapping**, **Active**, **Throttle**, **BeginUpdate**/**EndUpdate**, **Clear** and the before-append and data-changed events. It adds no new properties, only the three methods an application calls directly when it already has the values in hand and does not need **Mapping** to find them in a record.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | |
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
| `bool AppendCategory(string aText, double aValue)` | `bool` | Writes the value of **aText** in the bound category series (an upsert; X of **OnBeforeAppend** is the item index). False when the data source is inactive, no category series is bound, or **OnBeforeAppend** rejected it. |
| `bool AppendJSON(string aJSON)` | `bool` | Reads a JSON object, or an array of objects or arrays, through **Mapping**, the same way TsgcChartDataSource_JSON reads a document. Returns False on malformed JSON; it never raises for it. |
| `bool AppendLine(double aKey, double[] aValues)` | `bool` | Appends one line at **aKey** to the bound heatmap. False when the data source is inactive or no heatmap is bound. |
| `bool AppendOHLC(double aX, double aOpen, double aHigh, double aLow, double aClose, double aVolume)` | `bool` | Appends one candle to **OHLCBuffer**. False when the data source is inactive, **OHLCBuffer** is nil, or **OnBeforeAppendOHLC** rejected the candle. |
| `bool AppendValue(double aX, double aY)` | `bool` | Appends one point to **Buffer**. False when the data source is inactive, **Buffer** is nil, or **OnBeforeAppend** rejected the point. |
| `void BeginUpdate()` | `void` | |
| `void Clear()` | `void` | |
| `void Dispose()` | `void` | |
| `void EndUpdate()` | `void` | |

