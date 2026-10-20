# TsgcPivotChartTable

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid
host: none (model, shared by every host)
delphi: TsgcPivotChartTable (unit sgcPivotGrid_ChartTable)

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `IsgcUIChartSettings ChartSettings { get; }` | [IsgcUIChartSettings](../types/IsgcUIChartSettings.md) |
| `bool ColumnTotals { get; set; }` | `bool` |
| `TsgcPivotEngine Engine { get; set; }` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) |
| `string Name { get; set; }` | `string` |
| `object PivotGrid { get; set; }` | `object` |
| `bool RowTotals { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `int ChartColGroup(int aCol)` | `int` |
| `bool ChartColIsTotal(int aCol)` | `bool` |
| `int ChartGroupCount()` | `int` |
| `string ChartGroupName(int aGroup)` | `string` |
| `bool ChartRowIsTotal(int aRow)` | `bool` |
| `void Dispose()` | `void` |
| `bool GetChartColumnTotals()` | `bool` |
| `bool GetChartRowTotals()` | `bool` |
| `void SetChartColumnTotals(bool aValue)` | `void` |
| `void SetChartRowTotals(bool aValue)` | `void` |
| `void SetChartSettings(IsgcUIChartSettings aSettings)` | `void` |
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

