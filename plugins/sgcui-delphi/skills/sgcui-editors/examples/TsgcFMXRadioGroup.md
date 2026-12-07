# TsgcFMXRadioGroup - Example

Extracted from `uEditorThemes.pas` in the **Editors/FMX/00.QuickStart/03.EditorThemes** demo: the interface `uses` clause, the `TsgcFMXRadioGroup` instance declarations and the routines that use them.

API reference: [TsgcFMXRadioGroup](../reference/api/TsgcFMXRadioGroup.md)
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

    rdgTheme: TsgcFMXRadioGroup;

procedure TfrmEditorThemes.rdgThemeChange(Sender: TObject);
begin
  if rdgTheme.ItemIndex = 1 then
    DoApplyTheme(utDark)
  else
    DoApplyTheme(utLight);
end;

```

