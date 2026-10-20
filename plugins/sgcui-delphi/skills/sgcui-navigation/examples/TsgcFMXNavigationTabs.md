# TsgcFMXNavigationTabs - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/NavigationShellFMX** demo: the interface `uses` clause, the `TsgcFMXNavigationTabs` instance declarations and the routines that use them.

API reference: [TsgcFMXNavigationTabs](../reference/api/TsgcFMXNavigationTabs.md)
Source demo: `Navigation/Delphi/NavigationShellFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.Actions, System.ImageList,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.Dialogs,
  FMX.StdCtrls, FMX.Objects, FMX.Layouts, FMX.ActnList, FMX.ImgList,
  FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcUICore_Commands,
  sgcNavigation_Model, sgcNavigation_FMX, sgcNavigation_Tabs,
  sgcNavigation_Tabs_FMX, sgcNavigation_Palette, sgcNavigation_Palette_FMX;

    Tabs: TsgcFMXNavigationTabs;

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
  lblStatus.Text := Format('%d tabs open, active: %s',
    [Tabs.Tabs.Count, DoTabCaption]);
end;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
var
  i: Integer;
  oComponent: TComponent;
begin
  FTheme := aTheme;
  Nav.Theme := aTheme;
  Tabs.Theme := aTheme;
  Crumb.Theme := aTheme;
  Palette.Theme := aTheme;
  rctRoot.Fill.Color := TAlphaColor(sgcUIThemeColors(aTheme).Surface);
  sgcUIApplyThemeFMX(chkDark, aTheme, False);
  sgcUIApplyThemeFMX(chkRTL, aTheme, False);
  sgcUIApplyThemeFMX(lblStatus, aTheme, False);
  // the labels of the pages
  for i := 0 to ComponentCount - 1 do
  begin
    oComponent := Components[i];
    if (oComponent is TLayout) and (TLayout(oComponent).Parent = layPages) then
      sgcUIApplyThemeToForm(TLayout(oComponent), aTheme);
  end;
end;

procedure TFormMain.actCloseTabExecute(Sender: TObject);
begin
  if Tabs.ActiveIndex >= 0 then
    Tabs.Model.CloseTab(Tabs.ActiveIndex);
  DoUpdateStatus;
end;

procedure TFormMain.DoRunTest;
var
  i, vMaxDepth, vCount: Integer;
  vKey: Word;
  vChar: Char;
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

    // 6. command palette: shortcut, then a query executes a command
    vKey := vkP;
    vChar := #0;
    DoCheck('Ctrl+Shift+P opens the palette', Palette.HandleFormKey(vKey, vChar,
      [ssCtrl, ssShift]) and Palette.Visible);
    DoCheck('palette runs Toggle theme', DoPaletteRun('toggle th',
      'Toggle theme') and (Nav.Theme = utDark) and (Tabs.Theme = utDark));
    DoCheck('palette closed', not Palette.Visible);
    DoCheck('palette lists the bar', DoPaletteRun('passwords',
      'Go to Settings > Security > Passwords') and (Nav.SelectedIndex = 17) and
      (DoTabCaption = 'Passwords'));
    DoCheck('palette remembers the commands', Palette.Recent.Count = 2);

    // 7. right to left
    DoCheck('palette runs Toggle right to left', DoPaletteRun('right to left',
      'Toggle right to left'));
    Application.ProcessMessages;
    DoCheck('bar is right to left', (Nav.ResolvedBiDiMode = bdRightToLeft) and
      (Nav.Align = TAlignLayout.Right));
    DoCheck('tabs and breadcrumb are right to left',
      (Tabs.ResolvedBiDiMode = bdRightToLeft) and
      (Crumb.ResolvedBiDiMode = bdRightToLeft));
    chkRTL.IsChecked := False;
    Application.ProcessMessages;
    DoCheck('back to left to right', (Nav.ResolvedBiDiMode = bdLeftToRight) and
      (Nav.Align = TAlignLayout.Left));
    chkDark.IsChecked := False;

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

