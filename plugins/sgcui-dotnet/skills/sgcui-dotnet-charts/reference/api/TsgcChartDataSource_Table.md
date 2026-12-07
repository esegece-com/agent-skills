# TsgcChartDataSource_Table

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartDataSource_Table (unit sgcCharts_DataSource_Table)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_DataSource_Table

Loads chart data from any table that implements the `IsgcUITable` interface of sgcUICore (unit `sgcUICore_Table`), for example the data model of an sgcGrid grid, without a dependency between the two products. The component descends from TsgcChartDataSource and inherits **Buffer**, **Series**, **Active**, **Throttle** and the before-append and data-changed events; it does not use the inherited **Mapping** paths, since columns are named directly.

**XColumn** and **YColumn** name the columns, compared case-insensitively with the column names of the table (for sgcGrid, the column **FieldName**). An empty **XColumn** makes X the 0-based row index. A date/time value gives its `TDateTime` as X, a numeric value is converted by **Mapping.TimeFormat** and a text value is parsed like CSV text. A row with an empty or unconvertible X or Y gives no point. Rows are read in the order of the table, which for sgcGrid is the sorted and filtered view.

The source registers a listener on the table. Every change of the table reloads the whole table when **Active** is True and the table version moved since the last load. The reload runs in the thread that changed the table, and the chart notification is then delivered like for the other data sources. A table bound with **SetTable** must be unbound with `SetTable(nil)` before it is freed; a **Table** component is unbound automatically.

### Category series and heatmaps

With a category series each row calls **SetValue**(label, Y), and a row with an empty label writes no item; without **LabelColumn** each row sets the item at its X (the row index when **XColumn** is empty). A reload runs inside **BeginReload** / **EndReload** of the series, so the items keep their colours and flags and the items of removed rows disappear. With a heatmap every load replaces the matrix with one line per row (the key is X when **XColumn** is set, else the row index). The cells are the **YColumn** columns separated by `;`, or, when **YColumn** is empty, every numeric column except **XColumn** and the label columns; the cell labels are the column names. This is the path for a pivot result or a grid.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | |
| `TsgcChartBuffer Buffer { get; set; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | |
| `string LabelColumn { get; set; }` | `string` | Item text column of a bound category series, or several columns separated by `;`, whose texts are joined with the **PathDelimiter** of a treemap (so a table with Region, Country and City columns feeds a three-level treemap) and with `/` otherwise; empty trailing parts are dropped. For a heatmap, the line labels. |
| `TsgcChartDataMapping Mapping { get; set; }` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) | |
| `TsgcChartOHLCBuffer OHLCBuffer { get; set; }` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | |
| `TsgcChartBeforeAppendEvent OnBeforeAppend { get; set; }` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) | |
| `TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC { get; set; }` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) | |
| `TsgcChartNotifyEvent OnDataChanged { get; set; }` | [TsgcChartNotifyEvent](../types/TsgcChartNotifyEvent.md) | |
| `TsgcChartSeries Series { get; set; }` | [TsgcChartSeries](../types/TsgcChartSeries.md) | |
| `object Table { get; set; }` | `object` | A component that implements `IsgcUITable`. Assigning a component that does not implement it raises an exception. |
| `int Throttle { get; set; }` | `int` | |
| `string XColumn { get; set; }` | `string` | Column holding X. Empty means the 0-based row index. |
| `string YColumn { get; set; }` | `string` | Column holding Y. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void BeginUpdate()` | `void` | |
| `void Clear()` | `void` | |
| `void Dispose()` | `void` | |
| `void EndUpdate()` | `void` | |
| `IsgcUITable GetTable()` | [IsgcUITable](../types/IsgcUITable.md) | Returns the bound table, nil when none is bound. |
| `void LoadFromTable()` | `void` | Appends every row of the table, holding the table lock while it reads, and sends one notification at the end. |
| `void Refresh()` | `void` | Clears the buffers and loads the table again. Does nothing when no table is bound. |
| `void SetTable(IsgcUITable aTable)` | `void` | Binds any object that implements `IsgcUITable`, for example the **Data** model of an sgcGrid grid. nil unbinds. |

