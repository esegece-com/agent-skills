# TsgcPivotSource_DataSet

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid
host: none (model, shared by every host)
delphi: TsgcPivotSource_DataSet (unit sgcPivotGrid_Source_DataSet)

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPivotGrid_Source_DataSet

**TsgcPivotSource_DataSet** is a non visual component that copies a TDataSet into a pivot engine through a TDataLink, and reloads it when the data changes. See Quick Start DataSet.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Loads the data now and keeps it up to date. Default False. |
| `TsgcPivotSourceColumns Columns { get; set; }` | [TsgcPivotSourceColumns](../types/TsgcPivotSourceColumns.md) | The columns to load. Empty loads every column. |
| `DataTable DataSet { get; set; }` | `DataTable` | The dataset to load. |
| `TsgcPivotEngine Engine { get; set; }` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | Public. The engine the source writes to: an engine assigned in code, else the engine of PivotGrid. |
| `bool LiveUpdates { get; set; }` | `bool` | Reloads when the data changes while Active. Default True. |
| `object PivotGrid { get; set; }` | `object` | The pivot grid whose engine receives the data. |
| `int Throttle { get; set; }` | `int` | Milliseconds, 0 by default (every change reloads). The first change reloads at once; the changes within the next Throttle ms are coalesced into one reload when the window closes. Delphi 2010 and later. See Performance. |
| `bool UseDisplayLabels { get; set; }` | `bool` | When True, the caption of each column is TField.DisplayLabel when it differs from FieldName. A change reloads an active source. Default True. The engine ColumnCaptions win over these captions. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `void Load()` | `void` | Loads the dataset now, Active or not. |
| `void Refresh()` | `void` | Reloads when Active. |

