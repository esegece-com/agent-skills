# IsgcUITable

kind: interface
unit: sgcUICore_Table

## Overview

### IsgcGridDataHost

An interface of the unit sgcGrid_Data with one method, GetGridData, implemented by every component that owns a TsgcGridData: TsgcVCLGrid and TsgcFMXGrid. The data sources and the AI query find the data of their **Grid** property with sgcGridResolveData: first through IsgcGridDataHost, which works on every Delphi version, Delphi 7 included, then through a published property Data and, from Delphi 2010, a public property Data. Their GridData property, when assigned, always wins over Grid.

### IsgcUITable

The table interface of sgcUICore (unit sgcUICore_Table), implemented by TsgcGridData and delegated to it by the grids. It lets another product read the grid without depending on sgcGrid, as the sgcCharts TsgcChartDataSource_Table does. Rows are view rows and columns are Columns indexes.

| Method | Description |
| --- | --- |
| TableRowCount, TableColCount | The number of view rows and of columns. |
| TableColName(aCol) | The FieldName of a column. |
| TableValue(aRow, aCol), TableText(aRow, aCol) | Cells and CellText. |
| TableLock, TableUnlock | Lock and Unlock. |
| TableVersion | Incremented on every change. |
| TableAddListener, TableRemoveListener | Notify events raised after OnChange, on the thread of the change, with the data as Sender. |

Reference counting is disabled. The data is owned by its grid, so drop the interface reference before the grid is freed.

### Example

```pascal
uses
  Windows, SysUtils, Classes, Variants, Forms, Controls, DB,
  sgcUICore_Canvas, sgcUICore_Theme, sgcUICore_Table, sgcGrid_Columns,
  sgcGrid_Data, sgcGrid_Format, sgcGrid_Render, sgcGrid_IO,
  sgcGrid_Source_DataSet, sgcGrid_VCL;

procedure ReadAsTable(Grid: TsgcVCLGrid);
var
  oTable: IsgcUITable;
  i: Integer;
begin
  // no reference counting: the grid owns the data
  oTable := Grid.Data;
  oTable.TableLock;
  try
    for i := 0 to oTable.TableRowCount - 1 do
      OutputDebugString(PChar(oTable.TableText(i, 0)));
  finally
    oTable.TableUnlock;
  end;
end;
```

No public or published members.
