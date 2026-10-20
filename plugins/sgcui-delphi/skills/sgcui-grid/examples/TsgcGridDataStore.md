# TsgcGridDataStore - Example

Extracted from `frmMain.pas` in the **Grid/Delphi/TreeAndDetail** demo: the interface `uses` clause, the `TsgcGridDataStore` instance declarations and the routines that use them.

API reference: [TsgcGridDataStore](../reference/api/TsgcGridDataStore.md)
Source demo: `Grid/Delphi/TreeAndDetail` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  StdCtrls, ExtCtrls, DB, DBClient, MidasLib,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcGrid_Columns, sgcGrid_Data,
  sgcGrid_Render, sgcGrid_Lines, sgcGrid_Detail, sgcGrid_Source_DataSet,
  sgcGrid_VCL;

    OrdersStore: TsgcGridDataStore;

{ ... truncated, see the full demo at Grid/Delphi/TreeAndDetail/frmMain.pas }
```

