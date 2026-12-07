# TsgcPivotSource_Table

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

## Overview

**Unit:** sgcPivotGrid_Source_Table

**TsgcPivotSource_Table** copies any IsgcUITable into a pivot engine: a TsgcGridData, a TsgcVCLGrid or TsgcFMXGrid of sgcGrid, the result of another pivot, or your own class. It listens to the table and reloads it, under TableLock, when TableVersion moved. The reload runs on the thread that notifies the change.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Loads the data now and keeps it up to date. Default False. |
| `TsgcPivotSourceColumns Columns { get; set; }` | [TsgcPivotSourceColumns](TsgcPivotSourceColumns.md) | The columns to load. Empty loads every column. |
| `TsgcPivotEngine Engine { get; set; }` | [TsgcPivotEngine](TsgcPivotEngine.md) | Public. The engine the source writes to: an engine assigned in code, else the engine of PivotGrid. |
| `bool LiveUpdates { get; set; }` | `bool` | Reloads when the data changes while Active. Default True. |
| `object PivotGrid { get; set; }` | `object` | The pivot grid whose engine receives the data. |
| `object Table { get; set; }` | `object` | A component that implements IsgcUITable. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `IsgcUITable GetTable()` | [IsgcUITable](IsgcUITable.md) | The bound table. |
| `void Load()` | `void` | Loads the table now, Active or not, even when its version did not move. |
| `void Refresh()` | `void` | Reloads when Active. |
| `void SetTable(IsgcUITable aTable)` | `void` | Binds any object that implements IsgcUITable. nil unbinds. |

