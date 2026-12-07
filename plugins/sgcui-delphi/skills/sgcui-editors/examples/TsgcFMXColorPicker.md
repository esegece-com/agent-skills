# TsgcFMXColorPicker - Example

Extracted from `uEditorThemes.pas` in the **Editors/FMX/00.QuickStart/03.EditorThemes** demo: the interface `uses` clause, the `TsgcFMXColorPicker` instance declarations and the routines that use them.

API reference: [TsgcFMXColorPicker](../reference/api/TsgcFMXColorPicker.md)
Source demo: `Editors/FMX/00.QuickStart/03.EditorThemes` (file `uEditorThemes.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Variants, FMX.Types,
  FMX.Graphics, FMX.Dialogs, FMX.Controls.Presentation, System.Classes,
  FMX.Controls, FMX.Forms, FMX.StdCtrls,
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcUICore_Theme_FMX, sgcEditors_FMX,
  sgcEditors_FMX_Date, sgcEditors_FMX_Value, sgcEditors_FMX_CheckGroup,
  sgcEditors_FMX_RadioGroup, sgcEditors_FMX_Color;

    clrAccent: TsgcFMXColorPicker;

procedure TfrmEditorThemes.clrAccentSelect(Sender: TObject);
begin
  { SelectedColor is the ARGB colour of the swatch the user clicked }
  DoApplyAccent(clrAccent.SelectedColor);
end;

```

