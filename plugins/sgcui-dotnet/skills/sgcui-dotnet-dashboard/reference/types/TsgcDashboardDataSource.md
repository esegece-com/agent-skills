# TsgcDashboardDataSource

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard

## Properties

| Property | Type |
| --- | --- |
| `IList<string> Columns { get; }` | `IList<string>` |
| `TsgcDashboardFilter Filter { get; }` | [TsgcDashboardFilter](TsgcDashboardFilter.md) |
| `IsgcUITable Table { get; set; }` | [IsgcUITable](IsgcUITable.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AppendRow(object[] aValues)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void EndUpdate()` | `void` |
| `void LoadFrom(DataTable aTable)` | `void` |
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

