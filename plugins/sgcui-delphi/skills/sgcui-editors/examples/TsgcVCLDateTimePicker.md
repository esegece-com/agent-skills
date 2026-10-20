# TsgcVCLDateTimePicker - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/Gallery** demo: the interface `uses` clause, the `TsgcVCLDateTimePicker` instance declarations and the routines that use them.

API reference: [TsgcVCLDateTimePicker](../reference/api/TsgcVCLDateTimePicker.md)
Source demo: `Editors/Delphi/Gallery` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls, Math,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcEditors_Types, sgcEditors_VCL,
  sgcEditors_VCL_Date, sgcEditors_VCL_Value, sgcEditors_VCL_Color,
  sgcEditors_VCL_Token, sgcEditors_Button, sgcEditors_VCL_Button,
  sgcEditors_VCL_Mask, sgcEditors_VCL_Lookup, sgcEditors_VCL_Memo,
  sgcEditors_CheckGroup, sgcEditors_VCL_CheckGroup, sgcEditors_RadioGroup,
  sgcEditors_VCL_RadioGroup, sgcUICore_Font;

    dtpDateTime: TsgcVCLDateTimePicker;

{ ... truncated, see the full demo at Editors/Delphi/Gallery/frmMain.pas }
```

