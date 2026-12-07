# TsgcVCLDualListBox - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/DualList** demo: the interface `uses` clause, the `TsgcVCLDualListBox` instance declarations and the routines that use them.

API reference: [TsgcVCLDualListBox](../reference/api/TsgcVCLDualListBox.md)
Source demo: `Editors/Delphi/DualList` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls,
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcEditors_DualList, sgcEditors_VCL,
  sgcEditors_VCL_DualList;

    FDual: TsgcVCLDualListBox;

procedure TFormMain.FormCreate(Sender: TObject);
var
  i: Integer;
begin
  FChecks[0] := chkReorder;
  FChecks[1] := chkSort;
  FChecks[2] := chkFilter;
  FChecks[3] := chkReadOnly;
  FCheckLabels[0] := lblReorder;
  FCheckLabels[1] := lblSort;
  FCheckLabels[2] := lblFilter;
  FCheckLabels[3] := lblReadOnly;
  for i := 0 to CS_CHECK_COUNT - 1 do
    FCheckLabels[i].Tag := i;
  FUpdating := True;
  try
    FDual := TsgcVCLDualListBox.Create(Self);
    FDual.Parent := pnlCard;
    FDual.SetBounds(20, 64, 560, 322);
    FDual.TabOrder := 0;
    FDual.AvailableCaption := 'Available columns';
    FDual.SelectedCaption := 'Report columns';
    FDual.SortAvailable := True;
    FDual.OnMoving := OnDualMoving;
    FDual.OnChange := OnDualChange;
    DoDefaults;
  finally
    FUpdating := False;
  end;
  cbTheme.ItemIndex := 1;
  DoApplyTheme(utLight);
  DoShowSettings;
  DoShowStatus;
  ActiveControl := FDual;
end;

procedure TFormMain.DoDefaults;
var
  i: Integer;
begin
  // the report starts with the key column, the customer, the date and the
  // total; every other column is available, in alphabetical order
  FDual.SelectedItems.BeginUpdate;
  try
    FDual.SelectedItems.Clear;
    FDual.SelectedItems.Add(CS_LOCKED);
    FDual.SelectedItems.Add('Customer');
    FDual.SelectedItems.Add('Order date');
    FDual.SelectedItems.Add('Total');
  finally
    FDual.SelectedItems.EndUpdate;
  end;
  FDual.AvailableItems.BeginUpdate;
  try
    FDual.AvailableItems.Clear;
    for i := 0 to CS_COLUMN_COUNT - 1 do
      if FDual.SelectedItems.IndexOf(CS_COLUMNS[i]) < 0 then
        FDual.AvailableItems.Add(CS_COLUMNS[i]);
  finally
    FDual.AvailableItems.EndUpdate;
  end;
end;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
var
  i: Integer;
  vDef: TsgcUIThemeDef;
begin
  vDef := sgcUIThemeDef(aTheme);
  Color := DoColor(vDef.Overlay);
  pnlTop.Color := DoColor(vDef.Overlay);
  pnlBody.Color := DoColor(vDef.Overlay);
  pnlStatus.Color := DoColor(vDef.Overlay);
  pnlCard.Color := DoColor(vDef.Background);
  lblTheme.Font.Color := DoColor(vDef.Text);
  lblReport.Font.Color := DoColor(vDef.Text);
  lblHelp.Font.Color := DoColor(vDef.TextMuted);
  lblSettings.Font.Color := DoColor(vDef.Text);
  for i := 0 to CS_CHECK_COUNT - 1 do
    FCheckLabels[i].Font.Color := DoColor(vDef.Text);
  lblLocked.Font.Color := DoColor(vDef.TextMuted);
  lblStatus.Font.Color := DoColor(vDef.Text);
  lblNote.Font.Color := DoColor(vDef.TextMuted);
  FDual.Theme := aTheme;
end;

procedure TFormMain.DoShowSettings;
begin
  FUpdating := True;
  try
    chkReorder.Checked := FDual.ShowReorderButtons;
    chkSort.Checked := FDual.SortAvailable;
    chkFilter.Checked := FDual.ShowFilter;
    chkReadOnly.Checked := FDual.ReadOnly;
  finally
    FUpdating := False;
  end;
end;

procedure TFormMain.DoShowStatus;
var
  i: Integer;
  vCount, vOrder: string;
begin
  vOrder := '';
  for i := 0 to FDual.SelectedItems.Count - 1 do
  begin
    if i > 0 then
      vOrder := vOrder + ', ';
    vOrder := vOrder + IntToStr(i + 1) + '. ' + FDual.SelectedItems[i];
  end;
  if FDual.SelectedItems.Count = 1 then
    vCount := '1 report column, '
  else
    vCount := IntToStr(FDual.SelectedItems.Count) + ' report columns, ';
  lblStatus.Caption := vCount + IntToStr(FDual.AvailableItems.Count) +
    ' available. Order: ' + vOrder;
end;

procedure TFormMain.btnAddAllClick(Sender: TObject);
begin
  if not FDual.MoveAllToSelected then
    lblNote.Caption := 'Nothing moved: every column is in the report, or ' +
      'the control is ReadOnly.';
end;

procedure TFormMain.btnRemoveAllClick(Sender: TObject);
begin
  // OnMoving still runs for a move from code, so Order ID stays
  if not FDual.MoveAllToAvailable then
    lblNote.Caption := 'Nothing moved: only the locked column is left, or ' +
      'the control is ReadOnly.';
end;

procedure TFormMain.chkSettingClick(Sender: TObject);
begin
  if FUpdating then
    Exit;
  FDual.ShowReorderButtons := chkReorder.Checked;
  FDual.SortAvailable := chkSort.Checked;
  FDual.ShowFilter := chkFilter.Checked;
  FDual.ReadOnly := chkReadOnly.Checked;
  if FDual.ReadOnly then
    lblNote.Caption := 'ReadOnly: the rows can be selected and scrolled, ' +
      'but no column moves.'
  else
    lblNote.Caption := '';
end;

```

