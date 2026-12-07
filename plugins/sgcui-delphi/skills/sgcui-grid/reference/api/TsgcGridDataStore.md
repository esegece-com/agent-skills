# TsgcGridDataStore

unit: sgcGrid_Detail

Add `sgcGrid_Detail` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

A non-visual component, in the unit sgcGrid_Detail, that holds rows without showing them. Its job is to be the Source of the detail bands of a grid, see Master Detail. It is filled by a TsgcGridSource_DataSet whose Grid is the store, or by code, so a TDataSet detail works from the form designer without code. It is on the SGC Grid page of the component palette.

This feature is part of the Registered edition. The Community packages do not contain it.

TsgcGridDataStore descends from TComponent and implements IsgcGridDataHost and IsgcUITable, the latter delegated to Data.

### Use

- Set Detail.Source of a grid to the store, and DetailKeyField to the store column that holds the master key.
- Changes to the rows of the store, by code or by the TDataSet source, refill the open detail bands on the next frame.
- Freeing the store sets Detail.Source of the grid to nil.

### Example

A TDataSet of orders loaded into a store, shown as the detail of a customer grid:

```pascal
uses
  SysUtils, Classes, DB,
  sgcGrid_Detail, sgcGrid_Source_DataSet, sgcGrid_VCL;

procedure BindOrders(Grid: TsgcVCLGrid; Orders: TDataSet;
  Store: TsgcGridDataStore; Source: TsgcGridSource_DataSet);
begin
  // the TDataSet rows go into the store, not into a visible grid
  Source.DataSet := Orders;
  Source.Grid := Store;
  Source.KeyField := 'OrderID';
  // AutoColumns (True by default) creates the store columns from the fields
  Source.Active := True;
  // every expanded customer shows its orders
  Grid.Detail.Source := Store;
  Grid.Detail.MasterKeyField := 'CustomerID';
  Grid.Detail.DetailKeyField := 'CustomerID';
  Grid.Detail.Active := True;
end;
```

The same from the designer: set DataSet, Grid (the store), KeyField and Active on the TsgcGridSource_DataSet, then Detail.Source, Detail.MasterKeyField, Detail.DetailKeyField and Detail.Active on the grid. The TreeAndDetail demo works this way.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Data: TsgcGridData (read-only)` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * Data /* read-only */;` | The rows, read and written like the Data of a grid: AppendRow, UpdateRow, DeleteRow, BeginUpdate and EndUpdate. Public, read only. |
| `Columns: TsgcGridColumns` | [TsgcGridColumns](../types/TsgcGridColumns.md) | `__property TsgcGridColumns * Columns;` | The columns of the rows. Published, so they are set in the designer. With a TsgcGridSource_DataSet and AutoColumns True they are created from the fields. |

