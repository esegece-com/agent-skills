# TsgcVCLValidationSummary - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/BookingForm** demo: the interface `uses` clause, the `TsgcVCLValidationSummary` instance declarations and the routines that use them.

API reference: [TsgcVCLValidationSummary](../reference/api/TsgcVCLValidationSummary.md)
Source demo: `Editors/Delphi/BookingForm` (file `frmMain.pas`)

```pascal
uses
{$IF CompilerVersion >= 23}
  UITypes,
{$IFEND}
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls, ComCtrls, Math,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcEditors_Types, sgcEditors_VCL,
  sgcEditors_VCL_Date, sgcEditors_VCL_Value, sgcEditors_VCL_Color,
  sgcEditors_VCL_Token, sgcUICore_AI, sgcUICore_AI_SmartPaste,
  sgcUICore_SmartPaste_VCL, sgcEditors_VCL_Mask, sgcEditors_VCL_Lookup,
  sgcEditors_VCL_Memo, sgcUICore_Validation_VCL;

    vsmErrors: TsgcVCLValidationSummary;

{ ... truncated, see the full demo at Editors/Delphi/BookingForm/frmMain.pas }
```

