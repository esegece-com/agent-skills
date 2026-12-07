# TsgcGridDataStore

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid
host: none (model, shared by every host)
delphi: TsgcGridDataStore (unit sgcGrid_Detail)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

A non-visual component, in the unit sgcGrid_Detail, that holds rows without showing them. Its job is to be the Source of the detail bands of a grid, see Master Detail. It is filled by a TsgcGridSource_DataSet whose Grid is the store, or by code, so a TDataSet detail works from the form designer without code. It is on the SGC Grid page of the component palette.

This feature is part of the Registered edition. The Community packages do not contain it.

TsgcGridDataStore descends from TComponent and implements IsgcGridDataHost and IsgcUITable, the latter delegated to Data.

### Use

- Set Detail.Source of a grid to the store, and DetailKeyField to the store column that holds the master key.
- Changes to the rows of the store, by code or by the TDataSet source, refill the open detail bands on the next frame.
- Freeing the store sets Detail.Source of the grid to nil.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcGridColumns Columns { get; set; }` | [TsgcGridColumns](../types/TsgcGridColumns.md) | The columns of the rows. Published, so they are set in the designer. With a TsgcGridSource_DataSet and AutoColumns True they are created from the fields. |
| `TsgcGridData Data { get; }` | [TsgcGridData](../types/TsgcGridData.md) | The rows, read and written like the Data of a grid: AppendRow, UpdateRow, DeleteRow, BeginUpdate and EndUpdate. Public, read only. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void TableAddListener(TsgcUINotifyEvent aListener)` | `void` | |
| `int TableColCount()` | `int` | |
| `string TableColName(int aCol)` | `string` | |
| `void TableLock()` | `void` | |
| `void TableRemoveListener(TsgcUINotifyEvent aListener)` | `void` | |
| `int TableRowCount()` | `int` | |
| `string TableText(int aRow, int aCol)` | `string` | |
| `void TableUnlock()` | `void` | |
| `object TableValue(int aRow, int aCol)` | `object` | |
| `uint TableVersion()` | `uint` | |

