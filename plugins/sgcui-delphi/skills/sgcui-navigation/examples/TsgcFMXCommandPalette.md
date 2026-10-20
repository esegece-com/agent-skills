# TsgcFMXCommandPalette - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/DockingShellFMX** demo: the interface `uses` clause, the `TsgcFMXCommandPalette` instance declarations and the routines that use them.

API reference: [TsgcFMXCommandPalette](../reference/api/TsgcFMXCommandPalette.md)
Source demo: `Navigation/Delphi/DockingShellFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.Actions, System.IOUtils,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Objects, FMX.Layouts, FMX.ActnList, FMX.Memo, FMX.ListBox,
  FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcUICore_Commands,
  sgcNavigation_Model, sgcNavigation_FMX, sgcNavigation_Tabs,
  sgcNavigation_Dock, sgcNavigation_Dock_FMX, sgcNavigation_Palette,
  sgcNavigation_Palette_FMX;

    Palette: TsgcFMXCommandPalette;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
var
  i: Integer;
begin
  FTheme := aTheme;
  Dock.Theme := aTheme;
  FNav.Theme := aTheme;
  Palette.Theme := aTheme;
  rctRoot.Fill.Color := TAlphaColor(sgcUIThemeColors(aTheme).Surface);
  sgcUIApplyThemeFMX(chkDark, aTheme, False);
  sgcUIApplyThemeFMX(lblStatus, aTheme, False);
  sgcUIApplyThemeFMX(FPropList, aTheme, False);
  sgcUIApplyThemeFMX(FOutputMemo, aTheme, False);
  for i := 0 to Dock.Panels.Count - 1 do
    if Dock.Panels[i].Kind = dpkDocument then
      sgcUIApplyThemeFMX(DoMemoOf(Dock.Panels[i]), aTheme, False);
end;

procedure TFormMain.btnPaletteClick(Sender: TObject);
begin
  Palette.Show;
end;

procedure TFormMain.PaletteExecute(Sender: TObject;
  const aInfo: TsgcUICommandInfo);
begin
  DoLog('Command: ' + aInfo.Caption);
end;

function TFormMain.DoPaletteRun(const aQuery, aCaption: string): Boolean;
var
  i: Integer;
begin
  // what typing in the palette does, then Execute of the matching row
  Result := False;
  Palette.Controller.QueryChanged(aQuery);
  for i := 0 to Palette.Model.ResultCount - 1 do
    if SameText(Palette.Model.Results[i].Info.Caption, aCaption) then
    begin
      Palette.Close;
      Result := Palette.Model.Execute(i);
      Exit;
    end;
end;

{ ... truncated, see the full demo at Navigation/Delphi/DockingShellFMX/frmMain.pas }
```

