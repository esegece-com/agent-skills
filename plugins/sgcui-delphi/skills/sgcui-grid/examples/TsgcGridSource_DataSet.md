# TsgcGridSource_DataSet - Example

Extracted from `uGridDataSet.pas` in the **Grid/Delphi/00.QuickStart/04.DataSet** demo: the interface `uses` clause, the `TsgcGridSource_DataSet` instance declarations and the routines that use them.

API reference: [TsgcGridSource_DataSet](../reference/api/TsgcGridSource_DataSet.md)
Source demo: `Grid/Delphi/00.QuickStart/04.DataSet` (file `uGridDataSet.pas`)

```pascal
uses
  Classes, Controls, Forms, StdCtrls, ExtCtrls, SysUtils, DB, DBClient,
  DBCtrls, MidasLib,
  // sgc
  sgcGrid_VCL, sgcGrid_Source_DataSet;

    GridSource: TsgcGridSource_DataSet;

procedure TfrmGridDataSet.FormCreate(Sender: TObject);
begin
  CreateCustomers;
  { Loads every record into the grid. From now on the grid and the dataset
    stay in step on their own, no more code is needed. }
  GridSource.Active := True;
end;

```

