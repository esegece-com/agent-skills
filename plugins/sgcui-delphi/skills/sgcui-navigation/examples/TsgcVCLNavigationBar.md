# TsgcVCLNavigationBar - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/Accordion** demo: the interface `uses` clause, the `TsgcVCLNavigationBar` instance declarations and the routines that use them.

API reference: [TsgcVCLNavigationBar](../reference/api/TsgcVCLNavigationBar.md)
Source demo: `Navigation/Delphi/Accordion` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ActnList,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
{$IF CompilerVersion >= 24}
  System.Actions,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcNavigation_Model,
  sgcNavigation_VCL;

    Nav: TsgcVCLNavigationBar;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  chkMultiExpand.Checked := Nav.AllowMultiExpand;
  DoLog('Click a group header to expand or collapse it');
  // hidden switches used by the build verification:
  // /snapshot <file.png> opens the Admin group, switches to the dark theme,
  // saves the window to a PNG file and exits;
  // /test [file.txt] drives the groups and the actions, writes one
  // PASS / FAIL line per check to the file and exits with the failure count
  if (ParamCount >= 2) and SameText(ParamStr(1), '/snapshot') then
  begin
    FSnapshotFile := ParamStr(2);
    tmrSnapshot.Enabled := True;
  end
  else if (ParamCount >= 1) and SameText(ParamStr(1), '/test') then
  begin
    if ParamCount >= 2 then
      FTestFile := ParamStr(2)
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'accordion_test.txt';
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
begin
  Nav.Theme := aTheme;
  sgcUIApplyThemeVCL(pnlTop, aTheme, False);
  sgcUIApplyThemeVCL(lblTheme, aTheme, False);
  sgcUIApplyThemeVCL(memLog, aTheme, False);
end;

procedure TFormMain.chkMultiExpandClick(Sender: TObject);
begin
  // False: expanding a group collapses the other groups
  Nav.AllowMultiExpand := chkMultiExpand.Checked;
end;

procedure TFormMain.NavItemClick(Sender: TObject; aItem: TsgcNavigationItem);
begin
  // fired for every enabled item, before its OnClick or its Action
  DoLog('Item clicked: ' + aItem.Caption);
end;

procedure TFormMain.DoClickItem(aIndex: Integer);
var
  vRect: TRect;
  vPos: Integer;
begin
  // a real left click in the middle of the row, through the window messages
  Nav.ScrollIntoView(aIndex);
  vRect := Nav.ItemRect(aIndex);
  vPos := Integer(MakeLong((vRect.Left + vRect.Right) div 2,
    (vRect.Top + vRect.Bottom) div 2));
  Nav.Perform(WM_LBUTTONDOWN, MK_LBUTTON, vPos);
  Nav.Perform(WM_LBUTTONUP, 0, vPos);
end;

procedure TFormMain.DoRunTest;
begin
  FTestLines := TStringList.Create;
  try
    FTestFailed := 0;
    DoCheck('only Sales is expanded at startup',
      Nav.Items[CS_GROUP_SALES].Expanded and not Nav.Items[CS_GROUP_INVENTORY]
      .Expanded and not Nav.Items[CS_GROUP_ADMIN].Expanded);
    DoClickItem(CS_GROUP_INVENTORY);
    DoCheck('opening Inventory closes Sales (single expand)',
      Nav.Items[CS_GROUP_INVENTORY].Expanded and not Nav.Items[CS_GROUP_SALES]
      .Expanded);
    chkMultiExpand.Checked := True;
    DoCheck('the check box sets AllowMultiExpand', Nav.AllowMultiExpand);
    DoClickItem(CS_GROUP_SALES);
    DoClickItem(CS_GROUP_ADMIN);
    DoCheck('with AllowMultiExpand the three groups stay open',
      Nav.Items[CS_GROUP_SALES].Expanded and Nav.Items[CS_GROUP_INVENTORY]
      .Expanded and Nav.Items[CS_GROUP_ADMIN].Expanded);
    DoClickItem(CS_GROUP_ADMIN);
    DoCheck('a second click collapses Admin', not Nav.Items[CS_GROUP_ADMIN]
      .Expanded);
    DoClickItem(CS_ITEM_ORDERS);
    DoCheck('a click on Orders selects it', Nav.SelectedIndex = CS_ITEM_ORDERS);
    DoClickItem(CS_ITEM_EXPORT);
    DoCheck('a click on the Export item runs actExport', FExportCount = 1);
    chkExportEnabled.Checked := False;
    DoCheck('disabling the action disables the item',
      not Nav.Items[CS_ITEM_EXPORT].Enabled);
    DoClickItem(CS_ITEM_EXPORT);
    DoCheck('a click on the disabled item does not run the action',
      FExportCount = 1);
    chkExportEnabled.Checked := True;
    DoCheck('enabling the action enables the item',
      Nav.Items[CS_ITEM_EXPORT].Enabled);
    btnRenameClick(nil);
    DoCheck('renaming the action renames the item',
      Nav.Items[CS_ITEM_EXPORT].Caption = 'Export CSV');
    btnRenameClick(nil);
    DoCheck('renaming it back renames the item back',
      Nav.Items[CS_ITEM_EXPORT].Caption = 'Export');
    cbTheme.ItemIndex := 1;
    cbThemeChange(nil);
    DoCheck('the dark theme reaches the bar', Nav.Theme = utDark);
    FTestLines.Add(Format('RESULT: %d checks, %d failed', [FTestLines.Count,
      FTestFailed]));
    FTestLines.SaveToFile(FTestFile);
  finally
    FTestLines.Free;
    FTestLines := nil;
  end;
  ExitCode := FTestFailed;
end;

procedure TFormMain.tmrSnapshotTimer(Sender: TObject);
begin
  // first tick: multi expand, Admin open, Export renamed and disabled, dark
  // theme; second tick: repainted, save and exit
  Inc(FSnapshotStep);
  if FSnapshotStep = 1 then
  begin
    chkMultiExpand.Checked := True;
    Nav.Items[CS_GROUP_ADMIN].Expanded := True;
    Nav.Items[CS_GROUP_INVENTORY].Expanded := True;
    Nav.SelectedIndex := CS_ITEM_ORDERS;
    btnRenameClick(nil);
    chkExportEnabled.Checked := False;
    cbTheme.ItemIndex := 1;
    cbThemeChange(nil);
  end
  else
  begin
    tmrSnapshot.Enabled := False;
    DoSnapshot(FSnapshotFile);
    Close;
  end;
end;

```

