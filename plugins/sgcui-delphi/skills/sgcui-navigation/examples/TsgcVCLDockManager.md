# TsgcVCLDockManager - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/DockingShell** demo: the interface `uses` clause, the `TsgcVCLDockManager` instance declarations and the routines that use them.

API reference: [TsgcVCLDockManager](../reference/api/TsgcVCLDockManager.md)
Source demo: `Navigation/Delphi/DockingShell` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Menus,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcUICore_Commands,
  sgcNavigation_Model, sgcNavigation_VCL, sgcNavigation_Palette,
  sgcNavigation_Palette_VCL, sgcNavigation_Dock, sgcNavigation_Dock_VCL;

    Dock: TsgcVCLDockManager;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FLayoutFile := ExtractFilePath(ParamStr(0)) + CS_LAYOUT_FILE;
  // hidden switch used by the build verification: /test or --test
  // [file.txt] runs the checks, writes one PASS / FAIL line per check to the
  // file and exits with the failure count
  if (ParamCount >= 1) and (SameText(ParamStr(1), '/test') or
    SameText(ParamStr(1), '--test')) then
  begin
    FTestMode := True;
    if ParamCount >= 2 then
      FTestFile := ParamStr(2)
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'dockingshell_test.txt';
  end;
  // the Output panel starts auto hidden at the bottom edge
  Dock.Model.SetAutoHide(Dock.Model.FindPanel('Output'), True);
  // the initial layout, used by Reset layout
  FDefaultLayout := Dock.SaveLayout;
  // the layout of the last session (never in the self test)
  if not FTestMode and FileExists(FLayoutFile) then
    if not Dock.LoadLayoutFromFile(FLayoutFile) then
      DoLog('The saved layout could not be read, the initial layout is used');
  FTheme := utLight;
  DoApplyTheme(utLight);
  DoUpdateProperties;
  DoLog('Ready');
  if FTestMode then
    tmrTest.Enabled := True;
end;

procedure TFormMain.FormClose(Sender: TObject; var Action: TCloseAction);
begin
  // the layout of this session, loaded again on the next start
  if not FTestMode then
    try
      Dock.SaveLayoutToFile(FLayoutFile);
    except
      // a read only folder: the next start uses the initial layout
    end;
end;

procedure TFormMain.FormDestroy(Sender: TObject);
begin
  // no event handlers while the controls are destroyed (the fields are nil
  // when the form failed to load)
  if Dock <> nil then
  begin
    Dock.OnPanelStateChange := nil;
    Dock.OnActivePanelChange := nil;
    Dock.OnActiveDocumentChange := nil;
    Dock.OnPanelClose := nil;
  end;
  if Nav <> nil then
    Nav.OnSelectionChange := nil;
end;

function TFormMain.DoCreateMemo(const aName: string): TMemo;
begin
  Result := TMemo.Create(Self);
  Result.Visible := False;
  Result.Parent := Dock;
  Result.BorderStyle := bsNone;
  Result.ScrollBars := ssBoth;
  Result.WordWrap := False;
  Result.Font.Name := 'Consolas';
  Result.Font.Height := -13;
  Result.Lines.Text := DoDocumentText(aName);
  Result.OnChange := DocumentChange;
  sgcUIApplyThemeToForm(Result, FTheme);
end;

function TFormMain.DoOpenDocument(const aName: string): TsgcDockPanel;
var
  oMemo: TMemo;
begin
  // one document per name: show and activate it when it exists already
  Result := Dock.Model.FindPanel(aName);
  if Result = nil then
  begin
    oMemo := DoCreateMemo(aName);
    // inside BeginUpdate: the panel is placed once, as a document
    Dock.Panels.BeginUpdate;
    try
      Result := Dock.Panels.Add;
      Result.Name := aName;
      Result.Caption := aName;
      Result.Kind := dpkDocument;
      Result.Control := oMemo;
    finally
      Dock.Panels.EndUpdate;
    end;
    DoLog('Opened ' + aName);
  end
  else if not Result.Visible then
    Dock.ShowPanel(Result);
  Dock.ActivatePanel(Result);
end;

function TFormMain.DoNewDocument: TsgcDockPanel;
begin
  repeat
    Inc(FUntitled);
  until Dock.Model.FindPanel(CS_UNTITLED + IntToStr(FUntitled)) = nil;
  Result := DoOpenDocument(CS_UNTITLED + IntToStr(FUntitled));
end;

function TFormMain.DoPanelOfControl(aControl: TObject): TsgcDockPanel;
var
  i: Integer;
begin
  Result := nil;
  for i := 0 to Dock.Panels.Count - 1 do
    if Dock.Panels[i].Control = aControl then
    begin
      Result := Dock.Panels[i];
      Exit;
    end;
end;

procedure TFormMain.DockActivePanelChange(Sender: TObject);
begin
  DoUpdateProperties;
end;

procedure TFormMain.DockActiveDocumentChange(Sender: TObject);
var
  i: Integer;
  oDoc: TsgcDockPanel;
begin
  // the active document selects its file in the Explorer tree
  oDoc := Dock.Model.ActiveDocument;
  if (oDoc <> nil) and not FSyncing then
  begin
    FSyncing := True;
    try
      for i := 0 to Nav.Items.Count - 1 do
        if SameText(Nav.Items[i].Caption, oDoc.Name) then
        begin
          Nav.SelectedIndex := i;
          Break;
        end;
    finally
      FSyncing := False;
    end;
  end;
  DoUpdateProperties;
end;

procedure TFormMain.DockPanelStateChange(Sender: TObject;
  aPanel: TsgcDockPanel);
begin
  DoLog(aPanel.Caption + ' is ' + DoStateText(aPanel));
  DoUpdateProperties;
end;

procedure TFormMain.DockPanelClose(Sender: TObject; aPanel: TsgcDockPanel;
  var aAllow: Boolean);
begin
  // the panel is hidden, its Control is kept: the tree, the palette or a
  // loaded layout show it again
  DoLog('Closed ' + aPanel.Caption);
end;

procedure TFormMain.DockNewDocument(Sender: TObject; aPanel: TsgcDockPanel);
begin
  // the new tab button of the document area
  DoNewDocument;
end;

procedure TFormMain.DockRestorePanel(Sender: TObject; aPanel: TsgcDockPanel;
  var aAccept: Boolean);
begin
  // a saved layout names a document this session has not opened yet (a new
  // document or a file opened from the tree): give it a memo
  aAccept := aPanel.Kind = dpkDocument;
  if aAccept then
  begin
    aPanel.Control := DoCreateMemo(aPanel.Name);
    DoLog('Restored ' + aPanel.Name);
  end;
end;

procedure TFormMain.btnCloseClick(Sender: TObject);
begin
  if Dock.Model.ActiveDocument <> nil then
    Dock.ClosePanel(Dock.Model.ActiveDocument);
end;

procedure TFormMain.btnResetClick(Sender: TObject);
begin
  // the documents opened later are not in the initial layout: they keep
  // their place
  if Dock.LoadLayout(FDefaultLayout) then
    DoLog('Layout reset');
end;

procedure TFormMain.chkPinnedClick(Sender: TObject);
begin
  if not FUpdating and (Dock.Model.ActiveDocument <> nil) then
    Dock.Model.ActiveDocument.Pinned := chkPinned.Checked;
end;

procedure TFormMain.chkModifiedClick(Sender: TObject);
begin
  if not FUpdating and (Dock.Model.ActiveDocument <> nil) then
    Dock.Model.ActiveDocument.Modified := chkModified.Checked;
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

procedure TFormMain.DoUpdateProperties;
var
  vText: string;
  oPanel, oDoc: TsgcDockPanel;
begin
  oPanel := Dock.Model.ActivePanel;
  oDoc := Dock.Model.ActiveDocument;
  vText := 'Active panel: ';
  if oPanel <> nil then
    vText := vText + oPanel.Caption + ' (' + DoStateText(oPanel) + ')'
  else
    vText := vText + 'none';
  vText := vText + sLineBreak + 'Active document: ';
  if oDoc <> nil then
    vText := vText + oDoc.Caption
  else
    vText := vText + 'none';
  vText := vText + sLineBreak + Format('Panels: %d, floating windows: %d',
    [Dock.Panels.Count, Dock.Model.FloatCount]);
  lblProps.Caption := vText;
  // the options of the active document (setting Checked fires OnClick)
  FUpdating := True;
  try
    chkPinned.Enabled := oDoc <> nil;
    chkModified.Enabled := oDoc <> nil;
    chkPinned.Checked := (oDoc <> nil) and oDoc.Pinned;
    chkModified.Checked := (oDoc <> nil) and oDoc.Modified;
  finally
    FUpdating := False;
  end;
  if oDoc <> nil then
    lblStatus.Caption := 'Document: ' + oDoc.Caption
  else
    lblStatus.Caption := 'No document';
end;

{ ... truncated, see the full demo at Navigation/Delphi/DockingShell/frmMain.pas }
```

