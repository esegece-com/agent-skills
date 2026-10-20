# TsgcFMXDockManager - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/DockingShellFMX** demo: the interface `uses` clause, the `TsgcFMXDockManager` instance declarations and the routines that use them.

API reference: [TsgcFMXDockManager](../reference/api/TsgcFMXDockManager.md)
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

    Dock: TsgcFMXDockManager;

procedure TFormMain.FormCreate(Sender: TObject);
var
  i: Integer;
begin
  // hidden switches used by the build verification: /test or --test
  // [file.txt] runs the checks, writes one PASS / FAIL line per check to
  // the file and exits with the failure count; the saved layout is neither
  // loaded nor written in that mode
  for i := 1 to ParamCount do
    if SameText(ParamStr(i), '/test') or SameText(ParamStr(i), '--test') then
    begin
      FTestMode := True;
      if i < ParamCount then
        FTestFile := ParamStr(i + 1)
      else
        FTestFile := ExtractFilePath(ParamStr(0)) + 'dockingshellfmx_test.txt';
    end;
{$IF DEFINED(IOS) OR DEFINED(ANDROID)}
  // mobile rules: no floating windows (the component forces it as well)
  Dock.AllowFloating := False;
  actFloatProperties.Visible := False;
  FLayoutFile := TPath.Combine(TPath.GetDocumentsPath, CS_LAYOUT_FILE);
{$ELSE}
  FLayoutFile := ExtractFilePath(ParamStr(0)) + CS_LAYOUT_FILE;
{$ENDIF}
  Dock.OnPanelClose := DockPanelClose;
  Dock.OnPanelStateChange := DockPanelStateChange;
  Dock.OnActivePanelChange := DockActivePanelChange;
  Dock.OnActiveDocumentChange := DockActiveDocumentChange;
  Dock.OnRestorePanel := DockRestorePanel;
  Dock.OnNewDocument := DockNewDocument;
  DoBuildPanels;
  // the Output panel starts auto hidden at the bottom
  Dock.Model.SetAutoHide(FOutput, True);
  // Reset Layout loads the initial placement again
  FDefaultLayout := Dock.SaveLayout;
  if not FTestMode and FileExists(FLayoutFile) then
  begin
    if Dock.LoadLayoutFromFile(FLayoutFile) then
      DoLog('Layout loaded from ' + FLayoutFile)
    else
      DoLog('Layout file ignored: not a dock layout');
  end;
  DoApplyTheme(utLight);
  DoUpdateProperties;
  DoUpdateStatus;
  if FTestMode then
    tmrTest.Enabled := True;
end;

procedure TFormMain.FormClose(Sender: TObject; var Action: TCloseAction);
begin
  if not FTestMode then
    try
      Dock.SaveLayoutToFile(FLayoutFile);
    except
      // a read only folder: the layout is not kept
    end;
end;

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

function TFormMain.DoCreateMemo(const aName, aText: string): TMemo;
begin
  Result := TMemo.Create(Self);
  Result.WordWrap := True;
  Result.Lines.Text := aText;
  Result.TagString := aName;
  Result.Visible := False;
  Result.Parent := Dock;
  // assigned after the text: only the typing of the user marks it modified
  Result.OnChangeTracking := MemoChangeTracking;
  sgcUIApplyThemeFMX(Result, FTheme, False);
end;

function TFormMain.DoAddDocument(const aName, aText: string): TsgcDockPanel;
begin
  Result := Dock.Panels.Add;
  Result.Name := aName;
  Result.Caption := aName;
  Result.Hint := aName;
  Result.Kind := dpkDocument;
  Result.Placement := dplDocument;
  Result.Control := DoCreateMemo(aName, aText);
end;

procedure TFormMain.DoOpenDocument(const aName: string);
var
  oPanel: TsgcDockPanel;
begin
  // one document per file: activate it when it is open already
  oPanel := Dock.Model.FindPanel(aName);
  if oPanel = nil then
  begin
    oPanel := DoAddDocument(aName, DoDocumentText(aName));
    DoLog('Opened ' + aName);
  end
  else if not oPanel.Visible then
    Dock.ShowPanel(oPanel);
  Dock.ActivatePanel(oPanel);
end;

function TFormMain.DoNewDocument: TsgcDockPanel;
var
  vName: string;
begin
  repeat
    Inc(FUntitled);
    vName := 'Untitled ' + IntToStr(FUntitled) + '.txt';
  until Dock.Model.FindPanel(vName) = nil;
  Result := DoAddDocument(vName, '');
  Dock.ActivatePanel(Result);
  DoLog('New document ' + vName);
end;

function TFormMain.DoDocumentCount: Integer;
var
  i: Integer;
begin
  Result := 0;
  for i := 0 to Dock.Panels.Count - 1 do
    if (Dock.Panels[i].Kind = dpkDocument) and Dock.Panels[i].Visible then
      Inc(Result);
end;

procedure TFormMain.MemoChangeTracking(Sender: TObject);
var
  oPanel: TsgcDockPanel;
begin
  // the tab of a modified document shows the modified mark
  oPanel := Dock.Model.FindPanel(TMemo(Sender).TagString);
  if (oPanel <> nil) and not oPanel.Modified then
  begin
    oPanel.Modified := True;
    DoUpdateProperties;
  end;
end;

procedure TFormMain.DockPanelClose(Sender: TObject; aPanel: TsgcDockPanel;
  var aAllow: Boolean);
begin
  // the Control is never freed: a closed document can be shown again from
  // the Explorer or the command palette
  DoLog('Closed ' + aPanel.Caption);
end;

procedure TFormMain.DockPanelStateChange(Sender: TObject;
  aPanel: TsgcDockPanel);
begin
  DoLog(aPanel.Caption + ': ' + DoStateText(aPanel.State));
end;

procedure TFormMain.DockActivePanelChange(Sender: TObject);
begin
  DoUpdateStatus;
end;

procedure TFormMain.DockActiveDocumentChange(Sender: TObject);
begin
  DoUpdateProperties;
  DoUpdateStatus;
end;

procedure TFormMain.DockRestorePanel(Sender: TObject; aPanel: TsgcDockPanel;
  var aAccept: Boolean);
begin
  // LoadLayout met a panel that is not in Panels: a document of an earlier
  // session gets an empty memo, an unknown tool panel is dropped
  aAccept := aPanel.Kind = dpkDocument;
  if aAccept then
  begin
    Inc(FRestored);
    aPanel.Control := DoCreateMemo(aPanel.Name,
      'Restored by LoadLayout through OnRestorePanel.');
  end;
end;

{ ... truncated, see the full demo at Navigation/Delphi/DockingShellFMX/frmMain.pas }
```

