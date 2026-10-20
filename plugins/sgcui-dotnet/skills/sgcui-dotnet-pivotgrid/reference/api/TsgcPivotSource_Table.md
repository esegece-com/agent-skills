# TsgcPivotSource_Table

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid
host: none (model, shared by every host)
delphi: TsgcPivotSource_Table (unit sgcPivotGrid_Source_Table)

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcPivotSourceColumns Columns { get; set; }` | [TsgcPivotSourceColumns](../types/TsgcPivotSourceColumns.md) |
| `TsgcPivotEngine Engine { get; set; }` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) |
| `bool LiveUpdates { get; set; }` | `bool` |
| `object PivotGrid { get; set; }` | `object` |
| `object Table { get; set; }` | `object` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `IsgcUITable GetTable()` | [IsgcUITable](../types/IsgcUITable.md) |
| `void Load()` | `void` |
| `void Refresh()` | `void` |
| `void SetTable(IsgcUITable aTable)` | `void` |

