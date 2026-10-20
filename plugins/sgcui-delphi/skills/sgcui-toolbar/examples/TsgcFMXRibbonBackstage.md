# TsgcFMXRibbonBackstage - Example

Extracted from `frmMain.pas` in the **Toolbar/Delphi/RibbonShellFMX** demo: the interface `uses` clause, the `TsgcFMXRibbonBackstage` instance declarations and the routines that use them.

API reference: [TsgcFMXRibbonBackstage](../reference/api/TsgcFMXRibbonBackstage.md)
Source demo: `Toolbar/Delphi/RibbonShellFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.Actions, System.IOUtils, System.ImageList, FMX.Types, FMX.Controls,
  FMX.Forms, FMX.Graphics, FMX.Dialogs, FMX.StdCtrls, FMX.Objects,
  FMX.Menus, FMX.ActnList, FMX.ImgList, FMX.Memo, FMX.Memo.Types,
  FMX.ScrollBox, FMX.Text, FMX.Controls.Presentation, FMX.ListBox,
  FMX.Platform, FMX.Clipboard, System.Rtti,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcToolbar_FMX, sgcToolbar_Ribbon_Model,
  sgcToolbar_Ribbon_Controller, sgcToolbar_Ribbon_FMX;

    Backstage: TsgcFMXRibbonBackstage;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
var
  vTheme: TsgcUITheme;
  vText: TAlphaColor;
begin
  // System (utDefault) follows the theme of the operating system
  vTheme := aTheme;
  if vTheme = utDefault then
  begin
    vTheme := sgcUISystemTheme;
    if vTheme = utDefault then
      vTheme := utLight;
  end;
  FTheme := vTheme;
  Ribbon.Theme := vTheme;
  StatusBar.Theme := vTheme;
  DoItem('Light').Down := aTheme = utLight;
  DoItem('Dark').Down := aTheme = utDark;
  DoItem('System').Down := aTheme = utDefault;
  rctRoot.Fill.Color := TAlphaColor(sgcUIThemeColors(vTheme).Surface);
  Backstage.Color := TAlphaColor(sgcUIThemeColors(vTheme).Surface);
  sgcUIApplyThemeFMX(memEditor, vTheme, False);
  DoApplyTextColor;
  vText := TAlphaColor(sgcUIThemeColors(vTheme).Text);
  lblInfoTitle.TextSettings.FontColor := vText;
  lblInfo.TextSettings.FontColor := vText;
  lblOpenTitle.TextSettings.FontColor := vText;
  lblOptionsTitle.TextSettings.FontColor := vText;
  lblQATPosition.StyledSettings := lblQATPosition.StyledSettings -
    [TStyledSetting.FontColor];
  lblQATPosition.TextSettings.FontColor := vText;
  chkSaveLayout.StyledSettings := chkSaveLayout.StyledSettings -
    [TStyledSetting.FontColor];
  chkSaveLayout.TextSettings.FontColor := vText;
end;

{ ... truncated, see the full demo at Toolbar/Delphi/RibbonShellFMX/frmMain.pas }
```

