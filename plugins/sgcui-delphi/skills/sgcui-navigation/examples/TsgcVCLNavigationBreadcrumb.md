# TsgcVCLNavigationBreadcrumb - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/NavigationShell** demo: the interface `uses` clause, the `TsgcVCLNavigationBreadcrumb` instance declarations and the routines that use them.

API reference: [TsgcVCLNavigationBreadcrumb](../reference/api/TsgcVCLNavigationBreadcrumb.md)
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

    Crumb: TsgcVCLNavigationBreadcrumb;

function TFormMain.DoCrumbText: string;
var
  i: Integer;
begin
  Result := '';
  for i := 0 to Crumb.Segments.Count - 1 do
  begin
    if i > 0 then
      Result := Result + '/';
    Result := Result + Crumb.Segments[i].Caption;
  end;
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

procedure TFormMain.DoRunTest;
var
  i, vMaxDepth, vCount: Integer;
  vKey: Word;
  oPage: TComponent;
begin
  FTestLines := TStringList.Create;
  try
    Application.ProcessMessages;
    // 1. tree: three levels, expand and collapse
    vMaxDepth := 0;
    for i := 0 to Nav.Items.Count - 1 do
      if Nav.Items[i].Depth > vMaxDepth then
        vMaxDepth := Nav.Items[i].Depth;
    DoCheck('bar in tree mode', Nav.Mode = nbmTree);
    DoCheck('tree has three levels', vMaxDepth = 2);
    Nav.Model.CollapseAll;
    DoCheck('collapse all hides Inbox', not Nav.Model.IsItemShown(1));
    Nav.Model.Expand(0);
    DoCheck('expand Mail shows Inbox', Nav.Model.IsItemShown(1));
    DoCheck('expand Mail keeps Work hidden', not Nav.Model.IsItemShown(3));
    Nav.Model.ExpandAll;
    DoCheck('expand all shows Work', Nav.Model.IsItemShown(3));

    // 2. search filter: matches and their ancestors
    Nav.Filter := 'passw';
    DoCheck('filter shows Passwords', Nav.Model.IsItemShown(17));
    DoCheck('filter shows the ancestors', Nav.Model.IsItemShown(12) and
      Nav.Model.IsItemShown(16));
    DoCheck('filter hides Inbox', not Nav.Model.IsItemShown(1));
    Nav.Filter := '';
    DoCheck('empty filter shows Inbox', Nav.Model.IsItemShown(1));

    // 3. tabs: a tree item opens or activates a tab
    vCount := Tabs.Tabs.Count;
    DoCheck('Inbox open at start', (vCount = 1) and (DoTabCaption = 'Inbox'));
    Nav.ExecuteCommand(9);
    DoCheck('Calendar opens a tab', (Tabs.Tabs.Count = 2) and
      (DoTabCaption = 'Calendar'));
    Nav.ExecuteCommand(1);
    DoCheck('Inbox activates its tab', (Tabs.Tabs.Count = 2) and
      (DoTabCaption = 'Inbox'));
    oPage := Tabs.Model.ActiveTab.Control;
    DoCheck('active page shown', (oPage is TControl) and
      TControl(oPage).Visible);

    // 4. breadcrumb follows the selection
    Nav.ExecuteCommand(3);
    DoCheck('breadcrumb shows Mail/Folders/Work',
      DoCrumbText = 'Mail/Folders/Work');
    // SelectTab activates a tab as a click does (OnTabChange)
    Tabs.Model.SelectTab(Tabs.Tabs.IndexOfName(CS_ITEM_PREFIX + '9'));
    DoCheck('tab change selects Calendar', Nav.SelectedIndex = 9);
    DoCheck('breadcrumb shows Calendar', DoCrumbText = 'Calendar');

    // 5. tab close
    vCount := Tabs.Tabs.Count;
    oPage := Tabs.Model.ActiveTab.Control;
    actCloseTabExecute(nil);
    DoCheck('close tab removes the tab', (Tabs.Tabs.Count = vCount - 1) and
      (Tabs.Tabs.IndexOfName(CS_ITEM_PREFIX + '9') < 0));
    DoCheck('closed page hidden', not TControl(oPage).Visible);
    actNewTabExecute(nil);
    DoCheck('new tab', (Tabs.Tabs.Count = vCount) and
      (DoTabCaption = 'Untitled 1'));

    // 6. command palette: Ctrl+Shift+P opens it, a query executes a command
    vKey := Ord('P');
    DoCheck('Ctrl+Shift+P opens the palette', Palette.HandleFormKey(vKey,
      [ssCtrl, ssShift]) and Palette.Visible and (vKey = 0));
    Palette.Close;
    DoCheck('palette closed after Ctrl+Shift+P', not Palette.Visible);
    Palette.Show;
    DoCheck('palette shown', Palette.Visible);
    DoCheck('palette runs Toggle theme', DoPaletteRun('toggle th',
      'Toggle theme', '') and (Nav.Theme = utDark) and (Tabs.Theme = utDark) and
      (Ribbon.Theme = utDark));
    DoCheck('palette closed', not Palette.Visible);
    DoCheck('palette lists the bar', DoPaletteRun('passwords',
      'Go to Settings > Security > Passwords', '') and (Nav.SelectedIndex = 17)
      and (DoTabCaption = 'Passwords'));

    // 7. ribbon commands with their "Tab > Group" path
    DoCheck('palette finds the ribbon Paste', DoPaletteFind('paste', 'Paste',
      'Home > Clipboard') >= 0);
    DoCheck('palette runs the ribbon Paste', DoPaletteRun('paste', 'Paste',
      'Home > Clipboard') and (FLastRibbonItem = 'Paste'));
    vCount := Tabs.Tabs.Count;
    DoCheck('palette runs the ribbon New tab', DoPaletteRun('new tab',
      'New tab', 'Home > Tabs') and (Tabs.Tabs.Count = vCount + 1));
    DoCheck('palette remembers the commands', Palette.Recent.Count = 4);

    // 8. right to left
    DoCheck('palette runs Toggle right to left', DoPaletteRun('right to left',
      'Toggle right to left', ''));
    Application.ProcessMessages;
    DoCheck('bar is right to left', (Nav.UseRightToLeftAlignment) and
      (Nav.Align = alRight));
    DoCheck('tabs, breadcrumb and ribbon are right to left',
      Tabs.UseRightToLeftAlignment and Crumb.UseRightToLeftAlignment and
      Ribbon.UseRightToLeftAlignment);
    chkRTL.Checked := False;
    Application.ProcessMessages;
    DoCheck('back to left to right', not Nav.UseRightToLeftAlignment and
      (Nav.Align = alLeft));
    chkDark.Checked := False;

    FTestLines.Add(Format('RESULT: %d checks, %d failed',
      [FTestCount, FTestFailed]));
    FTestLines.SaveToFile(FTestFile);
  finally
    FTestLines.Free;
    FTestLines := nil;
  end;
  ExitCode := FTestFailed;
end;

```

