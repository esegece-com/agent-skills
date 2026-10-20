# TsgcGridServerProvider_DataSet - Example

Extracted from `frmMain.pas` in the **Grid/Delphi/ServerModeAndCards** demo: the interface `uses` clause, the `TsgcGridServerProvider_DataSet` instance declarations and the routines that use them.

API reference: [TsgcGridServerProvider_DataSet](../reference/api/TsgcGridServerProvider_DataSet.md)
Source demo: `Grid/Delphi/ServerModeAndCards` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, ComCtrls, DB, pngimage, UITypes,
  FireDAC.Stan.Intf, FireDAC.Stan.Option, FireDAC.Stan.Error,
  FireDAC.Stan.Param, FireDAC.Stan.Def, FireDAC.Stan.Pool, FireDAC.Stan.Async,
  FireDAC.Stan.ExprFuncs, FireDAC.UI.Intf, FireDAC.VCLUI.Wait,
  FireDAC.Phys.Intf, FireDAC.Phys, FireDAC.Phys.SQLite, FireDAC.Phys.SQLiteDef,
{$IF CompilerVersion >= 34}
  FireDAC.Phys.SQLiteWrapper.Stat,
{$IFEND}
  FireDAC.DatS, FireDAC.DApt.Intf, FireDAC.DApt, FireDAC.Comp.DataSet,
  FireDAC.Comp.Client,
  // sgc
  sgcGrid_Columns, sgcGrid_Data, sgcGrid_Lines, sgcGrid_Card, sgcGrid_VCL,
  sgcGrid_Server, sgcGrid_Server_SQL;

    FProvider: TsgcGridServerProvider_DataSet;

{ ... truncated, see the full demo at Grid/Delphi/ServerModeAndCards/frmMain.pas }
```

