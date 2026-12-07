# TsgcDashboardDataSource

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard

## Properties

| Property | Type |
| --- | --- |
| `TsgcDashboardStrings Columns { get; }` | [TsgcDashboardStrings](TsgcDashboardStrings.md) |
| `DataTable DataSet { get; set; }` | `DataTable` |
| `TsgcDashboardFilter Filter { get; }` | [TsgcDashboardFilter](TsgcDashboardFilter.md) |
| `bool Live { get; set; }` | `bool` |
| `IsgcUITable Table { get; set; }` | [IsgcUITable](IsgcUITable.md) |
| `int Throttle { get; set; }` | `int` |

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

