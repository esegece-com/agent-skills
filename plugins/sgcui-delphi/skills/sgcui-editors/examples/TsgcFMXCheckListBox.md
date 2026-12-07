# TsgcFMXCheckListBox - Example

Extracted from `frmMain.pas` in the **Editors/FMX/CheckList** demo: the interface `uses` clause, the `TsgcFMXCheckListBox` instance declarations and the routines that use them.

API reference: [TsgcFMXCheckListBox](../reference/api/TsgcFMXCheckListBox.md)
Source demo: `Editors/FMX/CheckList` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.StdCtrls, FMX.Objects,
  FMX.Layouts, FMX.ListBox, FMX.Graphics, FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcEditors_CheckList, sgcEditors_FMX,
  sgcEditors_FMX_CheckList;

    FList: TsgcFMXCheckListBox;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FChecks[0] := chkCheckAll;
  FChecks[1] := chkFilter;
  FChecks[2] := chkGrayed;
  FLastIndex := -1;
  FClicked := False;
  FUpdating := True;
  try
    FList := TsgcFMXCheckListBox.Create(Self);
    FList.Parent := rctCard;
    FList.SetBounds(20, 40, 330, 316);
    FList.TabOrder := 0;
    FList.ShowCheckAll := True;
    FList.ShowFilter := True;
    FList.OnChange := OnListChange;
    FList.OnClickCheck := OnListClickCheck;
    DoLoadColumns;
    chkCheckAll.IsChecked := FList.ShowCheckAll;
    chkFilter.IsChecked := FList.ShowFilter;
    chkGrayed.IsChecked := FList.AllowGrayed;
  finally
    FUpdating := False;
  end;
  cbTheme.ItemIndex := 1;
  DoApplyTheme(utLight);
  DoShowStatus;
end;

procedure TFormMain.DoLoadColumns;
var
  i, j: Integer;
begin
  FList.Items.BeginUpdate;
  try
    FList.Items.Clear;
    for i := 0 to CS_TABLE_COUNT - 1 do
      for j := 0 to CS_FIELD_COUNT - 1 do
        FList.Items.Add(CS_TABLES[i] + '.' + CS_FIELDS[j]);
  finally
    FList.Items.EndUpdate;
  end;
  // the Id and the Name of every table start checked
  for i := 0 to CS_TABLE_COUNT - 1 do
  begin
    FList.Checked[i * CS_FIELD_COUNT] := True;
    FList.Checked[i * CS_FIELD_COUNT + 1] := True;
  end;
  // Customers.Id is the key column: always exported, the user can not
  // toggle it
  FList.ItemEnabled[0] := False;
  FList.Filter := '';
  FList.ItemIndex := 1;
end;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
var
  i: Integer;
  vDef: TsgcUIThemeDef;
begin
  vDef := sgcUIThemeDef(aTheme);
  // TsgcUIColor and TAlphaColor are both $AARRGGBB
  Fill.Kind := TBrushKind.Solid;
  Fill.Color := TAlphaColor(vDef.Overlay);
  rctTop.Fill.Color := TAlphaColor(vDef.Overlay);
  rctStatus.Fill.Color := TAlphaColor(vDef.Overlay);
  rctCard.Fill.Color := TAlphaColor(vDef.Background);
  lblTheme.TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblColumns.TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblOptions.TextSettings.FontColor := TAlphaColor(vDef.Text);
  for i := 0 to CS_CHECK_COUNT - 1 do
    FChecks[i].TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblHelp.TextSettings.FontColor := TAlphaColor(vDef.TextMuted);
  lblExportTitle.TextSettings.FontColor := TAlphaColor(vDef.Text);
  lblExport.TextSettings.FontColor := TAlphaColor(vDef.TextMuted);
  lblStatus.TextSettings.FontColor := TAlphaColor(vDef.TextMuted);
  FList.Theme := aTheme;
end;

procedure TFormMain.DoShowStatus;
var
  i, vCount: Integer;
  vLast, vNames: string;
begin
  if not FClicked then
    vLast := 'no OnClickCheck yet'
  else if FLastIndex < 0 then
    vLast := 'last OnClickCheck index -1 (Select all)'
  else
    vLast := 'last OnClickCheck index ' + IntToStr(FLastIndex) + ' (' +
      FList.Items[FLastIndex] + ')';
  lblStatus.Text := 'CheckedCount ' + IntToStr(FList.CheckedCount) + ' of ' +
    IntToStr(FList.Items.Count) + ' items, ' + vLast;
  // the first checked columns, in the order of the list
  vNames := '';
  vCount := 0;
  for i := 0 to FList.Items.Count - 1 do
    if FList.Checked[i] then
    begin
      if vCount < CS_EXPORT_NAMES then
      begin
        if vNames <> '' then
          vNames := vNames + ', ';
        vNames := vNames + FList.Items[i];
      end;
      Inc(vCount);
    end;
  if vCount = 0 then
    vNames := 'Nothing to export.'
  else if vCount > CS_EXPORT_NAMES then
    vNames := vNames + ' and ' + IntToStr(vCount - CS_EXPORT_NAMES) + ' more.';
  lblExport.Text := vNames;
end;

procedure TFormMain.btnCheckAllClick(Sender: TObject);
begin
  // disabled items keep their state
  FList.CheckAll;
end;

procedure TFormMain.btnUncheckAllClick(Sender: TObject);
begin
  FList.UncheckAll;
end;

procedure TFormMain.btnLoadClick(Sender: TObject);
var
  i: Integer;
  vStart: Cardinal;
begin
  vStart := TThread.GetTickCount;
  FUpdating := True;
  try
    FList.Items.BeginUpdate;
    try
      FList.Items.Clear;
      for i := 1 to CS_BIG_COUNT do
        FList.Items.Add(Format('Sensor%.5d.Value', [i]));
    finally
      FList.Items.EndUpdate;
    end;
    // every tenth sensor starts checked
    i := 0;
    while i < CS_BIG_COUNT do
    begin
      FList.Checked[i] := True;
      Inc(i, 10);
    end;
    FList.Filter := '';
    FList.ItemIndex := 0;
  finally
    FUpdating := False;
  end;
  FClicked := False;
  DoShowStatus;
  lblStatus.Text := IntToStr(CS_BIG_COUNT) + ' items loaded in ' +
    IntToStr(TThread.GetTickCount - vStart) + ' ms, ' + lblStatus.Text;
end;

procedure TFormMain.chkOptionChange(Sender: TObject);
begin
  if FUpdating then
    Exit;
  FList.ShowCheckAll := chkCheckAll.IsChecked;
  FList.ShowFilter := chkFilter.IsChecked;
  FList.AllowGrayed := chkGrayed.IsChecked;
end;

```

