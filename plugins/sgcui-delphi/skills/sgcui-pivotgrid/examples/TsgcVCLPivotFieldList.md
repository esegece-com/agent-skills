# TsgcVCLPivotFieldList - Example

Extracted from `frmMain.pas` in the **PivotGrid/Delphi/AdvancedPivot** demo: the interface `uses` clause, the `TsgcVCLPivotFieldList` instance declarations and the routines that use them.

API reference: [TsgcVCLPivotFieldList](../reference/api/TsgcVCLPivotFieldList.md)
Source demo: `PivotGrid/Delphi/AdvancedPivot` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Math,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcPivotGrid_Types, sgcPivotGrid_Result, sgcPivotGrid_Fields,
  sgcPivotGrid_Engine, sgcPivotGrid_VCL, sgcPivotGrid_FieldList_VCL;

    FieldList: TsgcVCLPivotFieldList;

```

