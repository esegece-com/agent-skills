# TsgcVCLRadioGroup - Example

Extracted from `uEditorThemes.pas` in the **Editors/Delphi/00.QuickStart/03.EditorThemes** demo: the interface `uses` clause, the `TsgcVCLRadioGroup` instance declarations and the routines that use them.

API reference: [TsgcVCLRadioGroup](../reference/api/TsgcVCLRadioGroup.md)
Source demo: `Editors/Delphi/00.QuickStart/03.EditorThemes` (file `uEditorThemes.pas`)

```pascal
uses
  Classes, Controls, Forms, StdCtrls,
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcUICore_Theme_VCL, sgcEditors_VCL,
  sgcEditors_VCL_Date, sgcEditors_VCL_Value, sgcEditors_VCL_CheckGroup,
  sgcEditors_VCL_RadioGroup, sgcEditors_VCL_Color;

    rdgTheme: TsgcVCLRadioGroup;

procedure TfrmEditorThemes.rdgThemeChange(Sender: TObject);
begin
  if rdgTheme.ItemIndex = 1 then
    DoApplyTheme(utDark)
  else
    DoApplyTheme(utLight);
end;

```

