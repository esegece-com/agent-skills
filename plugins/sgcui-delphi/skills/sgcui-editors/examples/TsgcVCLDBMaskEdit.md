# TsgcVCLDBMaskEdit - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/DataAware** demo: the interface `uses` clause, the `TsgcVCLDBMaskEdit` instance declarations and the routines that use them.

API reference: [TsgcVCLDBMaskEdit](../reference/api/TsgcVCLDBMaskEdit.md)
Source demo: `Editors/Delphi/DataAware` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  StdCtrls, ExtCtrls, Mask, Math, DB, DBClient, Grids, DBGrids, DBCtrls,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcEditors_Types, sgcEditors_Button, sgcEditors_VCL, sgcEditors_VCL_Date,
  sgcEditors_VCL_Value, sgcEditors_VCL_DB, sgcUICore_Validation_VCL;

    dbmPhone: TsgcVCLDBMaskEdit;

{ ... truncated, see the full demo at Editors/Delphi/DataAware/frmMain.pas }
```

