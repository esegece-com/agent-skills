# TsgcChartDataSource_DataSet

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartDataSource_DataSet (unit sgcCharts_DataSource_DataSet)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_DataSource_DataSet

Loads chart data from the rows of a `TDataSet`. The component descends from TsgcChartDataSource and inherits **Buffer**, **OHLCBuffer**, **Active**, **Throttle** and the before-append and data-changed events; it does not use the inherited **Mapping** property, since fields are named directly.

**XField**, **YField** and **OpenField** to **VolumeField** name the fields. An empty **XField** makes X the 0-based record index. A date/time field gives its `TDateTime` as X; a numeric field is converted by **Mapping.TimeFormat** (Unix seconds or milliseconds); a text field is parsed like CSV text. A row with a null X or Y gives no point, a row with a null open, high, low or close gives no candle, and a null volume is 0.

### Live updates

With **Live** set to True, opening the dataset reloads the chart (**Refresh**) and closing it clears the chart. A posted, deleted or inserted record, a filter change or any other dataset change reloads through the inherited **Throttle**: the first change reloads at once, and the following changes inside the Throttle window are coalesced into one reload when the window closes. From Delphi 2010 that reload runs in the main thread through `TThread.Queue`. Delphi 7 to 2009 reload at once on every change.

Field edits that are not posted yet are ignored, and nothing reloads while the dataset is in an edit state. Each reload reads every row, so its cost is O(n) in the number of records. Raise **Throttle** for a large dataset that changes often. **Live** does nothing at design time or while the form loads; the link is made in `Loaded`.

In .NET, **Live** subscribes to the `RowChanged`, `RowDeleted` and `TableCleared` events of the `DataTable` with the same throttled reload. **FollowCursor** and **OnRecordScroll** have no .NET counterpart, since a `DataTable` has no cursor. See .NET Differences from Delphi.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | |
| `TsgcChartBuffer Buffer { get; set; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | |
| `string CloseField { get; set; }` | `string` | Fields holding the OHLC values. All four must be set for a row to produce a candle. |
| `DataTable DataSet { get; set; }` | `DataTable` | The dataset rows are loaded from. |
| `string ExtraFields { get; set; }` | `string` | Semicolon separated list of fields whose values fill the extra columns of **Buffer**, in order. A null or missing field gives NaN. The business series read these columns: Bubble `Size`, RangeArea `Low`, BoxPlot `Min;Q1;Q3;Max` (plus an optional fifth `Mean` field), Waterfall `Kind` (0 step, 1 subtotal, 2 total). |
| `string HighField { get; set; }` | `string` | Fields holding the OHLC values. All four must be set for a row to produce a candle. |
| `string LabelField { get; set; }` | `string` | Item text field of a bound category series (pie, radar, funnel, treemap): each row calls **SetValue**(text, Y), and a row with a null or empty text writes no item. Without **LabelField** each row sets the item at its X (the record index when **XField** is empty). See Category series and heatmaps. |
| `bool Live { get; set; }` | `bool` | Default False. True links the source to **DataSet** through a `TDataLink`, so the chart follows the dataset without code. See Live updates. |
| `string LowField { get; set; }` | `string` | Fields holding the OHLC values. All four must be set for a row to produce a candle. |
| `TsgcChartDataMapping Mapping { get; set; }` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) | |
| `TsgcChartOHLCBuffer OHLCBuffer { get; set; }` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | |
| `TsgcChartBeforeAppendEvent OnBeforeAppend { get; set; }` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) | |
| `TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC { get; set; }` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) | |
| `TsgcChartNotifyEvent OnDataChanged { get; set; }` | [TsgcChartNotifyEvent](../types/TsgcChartNotifyEvent.md) | |
| `string OpenField { get; set; }` | `string` | Fields holding the OHLC values. All four must be set for a row to produce a candle. |
| `TsgcChartSeries Series { get; set; }` | [TsgcChartSeries](../types/TsgcChartSeries.md) | |
| `int Throttle { get; set; }` | `int` | |
| `string VolumeField { get; set; }` | `string` | Field holding the volume. Optional; a null or unset field is 0. |
| `string XField { get; set; }` | `string` | Field holding X. Empty means the 0-based record index. |
| `string YField { get; set; }` | `string` | Field holding Y. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void BeginUpdate()` | `void` | |
| `void Clear()` | `void` | |
| `void Dispose()` | `void` | |
| `void EndUpdate()` | `void` | |
| `void LoadFromDataReader(IDataReader aReader)` | `void` | |
| `void LoadFromDataSet()` | `void` | Appends every row of the open **DataSet**, with controls disabled and the current record restored afterwards, and sends one notification at the end. Does nothing when **DataSet** is nil or closed. |
| `void Refresh()` | `void` | Clears the buffers and calls **LoadFromDataSet** again. Does nothing when **DataSet** is nil or closed. |

