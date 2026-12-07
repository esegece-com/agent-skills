# TsgcFMXSmartPasteButton - Example

Extracted from `frmMain.pas` in the **Editors/FMX/BookingForm** demo: the interface `uses` clause, the `TsgcFMXSmartPasteButton` instance declarations and the routines that use them.

API reference: [TsgcFMXSmartPasteButton](../reference/api/TsgcFMXSmartPasteButton.md)
Source demo: `Editors/FMX/BookingForm` (file `frmMain.pas`)

```pascal
uses
  System.Types, System.Variants, FMX.Types, FMX.Dialogs,
  FMX.Controls.Presentation, FMX.ListBox, FMX.DateTimeCtrls, FMX.Edit,
  FMX.Layouts, FMX.Memo, FMX.ScrollBox, FMX.Memo.Types, FMX.Objects,
  System.UITypes, System.SysUtils, System.Classes, FMX.Graphics,
  FMX.Controls, FMX.Forms, FMX.StdCtrls, System.Math,
{$IFDEF MSWINDOWS}Winapi.Windows, {$ENDIF}
{$IFDEF MSWINDOWS}Winapi.Messages, {$ENDIF}
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcEditors_Types, sgcEditors_FMX,
  sgcEditors_FMX_Date, sgcEditors_FMX_Value, sgcEditors_FMX_Color,
  sgcEditors_FMX_Token, sgcUICore_AI, sgcUICore_AI_SmartPaste,
  sgcUICore_SmartPaste_FMX, sgcEditors_FMX_Mask, sgcEditors_FMX_Lookup,
  sgcEditors_FMX_Memo, sgcUICore_Validation_FMX;

    btnSmartPaste: TsgcFMXSmartPasteButton;

{ ... truncated, see the full demo at Editors/FMX/BookingForm/frmMain.pas }
```

