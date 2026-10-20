# TsgcVCLNavigationTabs - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/NavigationShell** demo: the interface `uses` clause, the `TsgcVCLNavigationTabs` instance declarations and the routines that use them.

API reference: [TsgcVCLNavigationTabs](../reference/api/TsgcVCLNavigationTabs.md)
Source demo: `Navigation/Delphi/NavigationShell` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ActnList, ImgList,
{$IF CompilerVersion >= 20}
  PngImage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcUICore_Commands,
  sgcNavigation_Model, sgcNavigation_VCL, sgcNavigation_Tabs,
  sgcNavigation_Tabs_VCL, sgcNavigation_Palette, sgcNavigation_Palette_VCL,
  sgcToolbar_Ribbon_Model, sgcToolbar_Ribbon_VCL;

    Tabs: TsgcVCLNavigationTabs;

procedure TFormMain.DoOpenItem(aIndex: Integer);
var
  vTab: Integer;
  oItem: TsgcNavigationItem;
  oTab: TsgcNavigationTab;
begin
  if (aIndex < 0) or (aIndex >= Nav.Items.Count) then
    Exit;
  oItem := Nav.Items[aIndex];
  // one tab per item: activate it when it is open already
  vTab := Tabs.Tabs.IndexOfName(CS_ITEM_PREFIX + IntToStr(aIndex));
  if vTab < 0 then
  begin
    oTab := Tabs.Tabs.Add;
    oTab.Name := CS_ITEM_PREFIX + IntToStr(aIndex);
    oTab.Caption := oItem.Caption;
    oTab.ImageIndex := oItem.ImageIndex;
    oTab.Hint := oItem.Hint;
    oTab.Tag := aIndex;
    oTab.Control := DoCreatePage(oItem.Caption, Nav.Model.ItemPath(aIndex) +
      sLineBreak + sLineBreak + oItem.Hint);
    vTab := oTab.Index;
  end;
  Tabs.ActiveIndex := vTab;
end;

procedure TFormMain.TabsTabChange(Sender: TObject);
var
  oTab: TsgcNavigationTab;
begin
  // the active tab selects its item in the bar (the breadcrumb follows)
  oTab := Tabs.Model.ActiveTab;
  if not FSyncing and (oTab <> nil) and (oTab.Tag >= 0) then
  begin
    FSyncing := True;
    try
      Nav.SelectedIndex := oTab.Tag;
    finally
      FSyncing := False;
    end;
  end;
  DoUpdateStatus;
end;

procedure TFormMain.TabsTabClose(Sender: TObject; aIndex: Integer;
  var aAllow: Boolean);
begin
  // the strip does not free the Control: hide it, it is freed with the form
  if Tabs.Tabs[aIndex].Control is TControl then
    TControl(Tabs.Tabs[aIndex].Control).Visible := False;
end;

procedure TFormMain.TabsNewTab(Sender: TObject);
var
  oTab: TsgcNavigationTab;
begin
  Inc(FUntitled);
  oTab := Tabs.Tabs.Add;
  oTab.Caption := 'Untitled ' + IntToStr(FUntitled);
  oTab.Name := 'untitled' + IntToStr(FUntitled);
  oTab.ImageIndex := 17;
  oTab.Tag := -1;
  oTab.Control := DoCreatePage(oTab.Caption,
    'A tab that is not linked to an item of the bar.');
  Tabs.ActiveIndex := oTab.Index;
  DoUpdateStatus;
end;

function TFormMain.DoTabCaption: string;
begin
  if Tabs.Model.ActiveTab <> nil then
    Result := Tabs.Model.ActiveTab.Caption
  else
    Result := '';
end;

procedure TFormMain.DoUpdateStatus;
begin
  lblStatus.Caption := Format('%d tabs open, active: %s',
    [Tabs.Tabs.Count, DoTabCaption]);
end;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
var
  i: Integer;
begin
  FTheme := aTheme;
  Ribbon.Theme := aTheme;
  Nav.Theme := aTheme;
  Tabs.Theme := aTheme;
  Crumb.Theme := aTheme;
  Palette.Theme := aTheme;
  sgcUIApplyThemeToForm(pnlTop, aTheme);
  sgcUIApplyThemeVCL(pnlPages, aTheme, False);
  // the pages
  for i := 0 to pnlPages.ControlCount - 1 do
    if pnlPages.Controls[i] is TWinControl then
      sgcUIApplyThemeToForm(TWinControl(pnlPages.Controls[i]), aTheme);
end;

procedure TFormMain.actCloseTabExecute(Sender: TObject);
begin
  if Tabs.ActiveIndex >= 0 then
    Tabs.Model.CloseTab(Tabs.ActiveIndex);
  DoUpdateStatus;
end;

{ ... truncated, see the full demo at Navigation/Delphi/NavigationShell/frmMain.pas }
```

