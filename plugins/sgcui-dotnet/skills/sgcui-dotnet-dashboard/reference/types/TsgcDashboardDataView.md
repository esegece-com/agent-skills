# TsgcDashboardDataView

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard

## Properties

| Property | Type |
| --- | --- |
| `TsgcDashboardAggregate Aggregate { get; set; }` | [TsgcDashboardAggregate](TsgcDashboardAggregate.md) |
| `string GroupBy { get; set; }` | `string` |
| `bool IgnoreFilter { get; set; }` | `bool` |
| `TsgcDashboardDataSource Source { get; set; }` | [TsgcDashboardDataSource](TsgcDashboardDataSource.md) |
| `object Tile { get; set; }` | `object` |
| `TsgcDashboardStrings ValueColumns { get; }` | [TsgcDashboardStrings](TsgcDashboardStrings.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `void TableAddListener(TsgcUINotifyEvent aListener)` | `void` |
| `int TableColCount()` | `int` |
| `string TableColName(int aCol)` | `string` |
| `void TableLock()` | `void` |
| `void TableRemoveListener(TsgcUINotifyEvent aListener)` | `void` |
| `int TableRowCount()` | `int` |
| `string TableText(int aRow, int aCol)` | `string` |
| `void TableUnlock()` | `void` |
| `object TableValue(int aRow, int aCol)` | `object` |
| `uint TableVersion()` | `uint` |

