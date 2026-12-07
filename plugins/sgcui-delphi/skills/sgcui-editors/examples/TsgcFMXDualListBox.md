# TsgcFMXDualListBox - Example

Extracted from `frmMain.pas` in the **Editors/FMX/DualList** demo: the interface `uses` clause, the `TsgcFMXDualListBox` instance declarations and the routines that use them.

API reference: [TsgcFMXDualListBox](../reference/api/TsgcFMXDualListBox.md)
Source demo: `Editors/FMX/DualList` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.StdCtrls, FMX.Objects,
  FMX.Layouts, FMX.ListBox, FMX.Graphics, FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcEditors_DualList, sgcEditors_FMX,
  sgcEditors_FMX_DualList;

    FDual: TsgcFMXDualListBox;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FChecks[0] := chkReorder;
  FChecks[1] := chkSort;
  FChecks[2] := chkFilter;
  FChecks[3] := chkReadOnly;
  FUpdating := True;
  try
    FDual := TsgcFMXDualListBox.Create(Self);
    FDual.Parent := rctCard;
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
  // TsgcUIColor and TAlphaColor are both $AARRGGBB
  Fill.Color := TAlphaColor(vDef.Overlay);
  rctTop.Fill.Color := TAlphaColor(vDef.Overlay);
  rctStatus.Fill.Color := TAlphaColor(vDef.Overlay);
  rctCard.Fill.Color := TAlphaColor(vDef.Background);
  lblTheme.TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblReport.TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblHelp.TextSettings.FontColor := TAlphaColor(vDef.TextMuted);
  lblSettings.TextSettings.FontColor := TAlphaColor(vDef.Text);
  for i := 0 to CS_CHECK_COUNT - 1 do
    FChecks[i].TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblLocked.TextSettings.FontColor := TAlphaColor(vDef.TextMuted);
  lblStatus.TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblNote.TextSettings.FontColor := TAlphaColor(vDef.TextMuted);
  FDual.Theme := aTheme;
end;

procedure TFormMain.DoShowSettings;
begin
  FUpdating := True;
  try
    chkReorder.IsChecked := FDual.ShowReorderButtons;
    chkSort.IsChecked := FDual.SortAvailable;
    chkFilter.IsChecked := FDual.ShowFilter;
    chkReadOnly.IsChecked := FDual.ReadOnly;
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
  lblStatus.Text := vCount + IntToStr(FDual.AvailableItems.Count) +
    ' available. Order: ' + vOrder;
end;

procedure TFormMain.btnAddAllClick(Sender: TObject);
begin
  if not FDual.MoveAllToSelected then
    lblNote.Text := 'Nothing moved: every column is in the report, or ' +
      'the control is ReadOnly.';
end;

procedure TFormMain.btnRemoveAllClick(Sender: TObject);
begin
  // OnMoving still runs for a move from code, so Order ID stays
  if not FDual.MoveAllToAvailable then
    lblNote.Text := 'Nothing moved: only the locked column is left, or ' +
      'the control is ReadOnly.';
end;

procedure TFormMain.chkSettingChange(Sender: TObject);
begin
  if FUpdating then
    Exit;
  FDual.ShowReorderButtons := chkReorder.IsChecked;
  FDual.SortAvailable := chkSort.IsChecked;
  FDual.ShowFilter := chkFilter.IsChecked;
  FDual.ReadOnly := chkReadOnly.IsChecked;
  if FDual.ReadOnly then
    lblNote.Text := 'ReadOnly: the rows can be selected and scrolled, ' +
      'but no column moves.'
  else
    lblNote.Text := '';
end;

```

