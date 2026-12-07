# TsgcPivotSource_DataSet - Example

Extracted from `uPivotDataSet.pas` in the **PivotGrid/Delphi/00.QuickStart/04.PivotDataSet** demo: the interface `uses` clause, the `TsgcPivotSource_DataSet` instance declarations and the routines that use them.

API reference: [TsgcPivotSource_DataSet](../reference/api/TsgcPivotSource_DataSet.md)
Source demo: `PivotGrid/Delphi/00.QuickStart/04.PivotDataSet` (file `uPivotDataSet.pas`)

```pascal
uses
  Classes, Controls, Forms, StdCtrls, ExtCtrls, Grids, DBGrids, DBCtrls,
  DB, DBClient, MidasLib,
  // sgc
  sgcPivotGrid_Engine, sgcPivotGrid_VCL, sgcPivotGrid_Source_DataSet;

    PivotSource: TsgcPivotSource_DataSet;

```

