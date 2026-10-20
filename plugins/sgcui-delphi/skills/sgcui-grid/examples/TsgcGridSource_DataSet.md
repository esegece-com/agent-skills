# TsgcGridSource_DataSet - Example

Extracted from `frmMain.pas` in the **Grid/Delphi/DataSetEditing** demo: the interface `uses` clause, the `TsgcGridSource_DataSet` instance declarations and the routines that use them.

API reference: [TsgcGridSource_DataSet](../reference/api/TsgcGridSource_DataSet.md)
Source demo: `Grid/Delphi/DataSetEditing` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, ComCtrls, Mask, DBCtrls, DB, DBClient,
  MidasLib,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
{$IF CompilerVersion >= 23}
  UITypes,
{$IFEND}
  // sgc
  sgcGrid_Columns, sgcGrid_Data, sgcGrid_VCL, sgcGrid_Source_DataSet;

    GridSource: TsgcGridSource_DataSet;

{ ... truncated, see the full demo at Grid/Delphi/DataSetEditing/frmMain.pas }
```

