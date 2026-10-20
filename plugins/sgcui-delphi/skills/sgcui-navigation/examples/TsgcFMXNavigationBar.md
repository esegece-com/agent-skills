# TsgcFMXNavigationBar - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/DockingShellFMX** demo: the interface `uses` clause, the `TsgcFMXNavigationBar` instance declarations and the routines that use them.

API reference: [TsgcFMXNavigationBar](../reference/api/TsgcFMXNavigationBar.md)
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

    FNav: TsgcFMXNavigationBar;

procedure TFormMain.DoBuildExplorer;

  procedure DoAddItem(const aCaption, aHint: string; aDepth: Integer);
  var
    oItem: TsgcNavigationItem;
  begin
    oItem := FNav.Items.Add;
    oItem.Caption := aCaption;
    oItem.Hint := aHint;
    oItem.Depth := aDepth;
  end;

begin
  FNav := TsgcFMXNavigationBar.Create(Self);
  FNav.Mode := nbmTree;
  FNav.Parent := Dock;
  DoAddItem('DockingShellFMX', 'The project', 0);
  DoAddItem('Documents', 'Text documents', 1);
  DoAddItem('welcome.txt', 'Open welcome.txt', 2);
  DoAddItem('notes.txt', 'Open notes.txt', 2);
  DoAddItem('readme.txt', 'Open readme.txt', 2);
  DoAddItem('todo.txt', 'Open todo.txt', 2);
  DoAddItem('Settings', 'Settings files', 1);
  DoAddItem('options.ini', 'Open options.ini', 2);
  DoAddItem('theme.ini', 'Open theme.ini', 2);
  FNav.OnSelectionChange := NavSelectionChange;
end;

procedure TFormMain.DoBuildPanels;
var
  oPanel: TsgcDockPanel;
begin
  DoBuildExplorer;
  FPropList := TListBox.Create(Self);
  FPropList.Parent := Dock;
  FOutputMemo := TMemo.Create(Self);
  FOutputMemo.ReadOnly := True;
  FOutputMemo.Parent := Dock;
  Dock.Model.BeginUpdate;
  try
    FExplorer := Dock.Panels.Add;
    FExplorer.Name := 'Explorer';
    FExplorer.Caption := 'Explorer';
    FExplorer.Hint := 'The files of the project';
    FExplorer.Placement := dplLeft;
    FExplorer.DockSize := 240;
    FExplorer.Control := FNav;

    FProperties := Dock.Panels.Add;
    FProperties.Name := 'Properties';
    FProperties.Caption := 'Properties';
    FProperties.Hint := 'The active document';
    FProperties.Placement := dplRight;
    FProperties.DockSize := 220;
    FProperties.Control := FPropList;

    FOutput := Dock.Panels.Add;
    FOutput.Name := 'Output';
    FOutput.Caption := 'Output';
    FOutput.Hint := 'The events of the dock manager';
    FOutput.Placement := dplBottom;
    FOutput.DockSize := 180;
    FOutput.Control := FOutputMemo;

    oPanel := DoAddDocument('welcome.txt', DoDocumentText('welcome.txt'));
    oPanel.Pinned := True;
    DoAddDocument('notes.txt', DoDocumentText('notes.txt'));
  finally
    Dock.Model.EndUpdate;
  end;
end;

procedure TFormMain.NavSelectionChange(Sender: TObject);
var
  vIndex: Integer;
begin
  vIndex := FNav.SelectedIndex;
  if (vIndex >= 0) and (vIndex < FNav.Items.Count) and
    (FNav.Items[vIndex].Depth = 2) then
    DoOpenDocument(FNav.Items[vIndex].Caption);
end;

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

{ ... truncated, see the full demo at Navigation/Delphi/DockingShellFMX/frmMain.pas }
```

