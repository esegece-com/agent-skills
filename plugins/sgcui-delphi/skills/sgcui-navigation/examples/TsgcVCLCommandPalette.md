# TsgcVCLCommandPalette - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/DockingShell** demo: the interface `uses` clause, the `TsgcVCLCommandPalette` instance declarations and the routines that use them.

API reference: [TsgcVCLCommandPalette](../reference/api/TsgcVCLCommandPalette.md)
Source demo: `Navigation/Delphi/DockingShell` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Menus,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcUICore_Commands,
  sgcNavigation_Model, sgcNavigation_VCL, sgcNavigation_Palette,
  sgcNavigation_Palette_VCL, sgcNavigation_Dock, sgcNavigation_Dock_VCL;

    Palette: TsgcVCLCommandPalette;

procedure TFormMain.btnPaletteClick(Sender: TObject);
begin
  Palette.Show;
end;

procedure TFormMain.PaletteExecute(Sender: TObject;
  const aInfo: TsgcUICommandInfo);
begin
  lblStatus.Caption := 'Command: ' + aInfo.Caption;
end;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
var
  i: Integer;
begin
  FTheme := aTheme;
  Dock.Theme := aTheme;
  Nav.Theme := aTheme;
  Palette.Theme := aTheme;
  sgcUIApplyThemeToForm(pnlTop, aTheme);
  // the content of every panel, wherever it is docked or floating
  for i := 0 to Dock.Panels.Count - 1 do
    if Dock.Panels[i].Control is TWinControl then
      sgcUIApplyThemeToForm(TWinControl(Dock.Panels[i].Control), aTheme);
end;

function TFormMain.DoPaletteFind(const aQuery, aCaption, aPath: string)
  : Integer;
var
  i: Integer;
  vInfo: TsgcUICommandInfo;
begin
  // what typing in the palette does: the matching row
  Result := -1;
  Palette.Controller.QueryChanged(aQuery);
  for i := 0 to Palette.Model.ResultCount - 1 do
  begin
    vInfo := Palette.Model.Results[i].Info;
    if SameText(vInfo.Caption, aCaption) and
      ((aPath = '') or SameText(vInfo.Path, aPath)) then
    begin
      Result := i;
      Exit;
    end;
  end;
end;

function TFormMain.DoPaletteRun(const aQuery, aCaption, aPath: string): Boolean;
var
  vIndex: Integer;
begin
  vIndex := DoPaletteFind(aQuery, aCaption, aPath);
  Result := vIndex >= 0;
  if Result then
  begin
    Palette.Close;
    Result := Palette.Model.Execute(vIndex);
  end;
end;

{ ... truncated, see the full demo at Navigation/Delphi/DockingShell/frmMain.pas }
```

