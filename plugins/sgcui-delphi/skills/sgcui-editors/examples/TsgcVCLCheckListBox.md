# TsgcVCLCheckListBox - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/CheckList** demo: the interface `uses` clause, the `TsgcVCLCheckListBox` instance declarations and the routines that use them.

API reference: [TsgcVCLCheckListBox](../reference/api/TsgcVCLCheckListBox.md)
Source demo: `Editors/Delphi/CheckList` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls,
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcEditors_CheckList, sgcEditors_VCL,
  sgcEditors_VCL_CheckList;

    FList: TsgcVCLCheckListBox;

procedure TFormMain.FormCreate(Sender: TObject);
var
  i: Integer;
begin
  FChecks[0] := chkCheckAll;
  FChecks[1] := chkFilter;
  FChecks[2] := chkGrayed;
  FCheckLabels[0] := lblCheckAll;
  FCheckLabels[1] := lblFilter;
  FCheckLabels[2] := lblGrayed;
  for i := 0 to CS_CHECK_COUNT - 1 do
    FCheckLabels[i].Tag := i;
  FLastIndex := -1;
  FClicked := False;
  FUpdating := True;
  try
    FList := TsgcVCLCheckListBox.Create(Self);
    FList.Parent := pnlCard;
    FList.SetBounds(20, 40, 330, 316);
    FList.TabOrder := 0;
    FList.ShowCheckAll := True;
    FList.ShowFilter := True;
    FList.OnChange := OnListChange;
    FList.OnClickCheck := OnListClickCheck;
    DoLoadColumns;
    chkCheckAll.Checked := FList.ShowCheckAll;
    chkFilter.Checked := FList.ShowFilter;
    chkGrayed.Checked := FList.AllowGrayed;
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
  Color := DoColor(vDef.Overlay);
  pnlTop.Color := DoColor(vDef.Overlay);
  pnlBody.Color := DoColor(vDef.Overlay);
  pnlStatus.Color := DoColor(vDef.Overlay);
  pnlCard.Color := DoColor(vDef.Background);
  lblTheme.Font.Color := DoColor(vDef.Text);
  lblColumns.Font.Color := DoColor(vDef.Text);
  lblOptions.Font.Color := DoColor(vDef.Text);
  for i := 0 to CS_CHECK_COUNT - 1 do
    FCheckLabels[i].Font.Color := DoColor(vDef.Text);
  lblHelp.Font.Color := DoColor(vDef.TextMuted);
  lblExportTitle.Font.Color := DoColor(vDef.Text);
  lblExport.Font.Color := DoColor(vDef.TextMuted);
  lblStatus.Font.Color := DoColor(vDef.TextMuted);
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
  lblStatus.Caption := 'CheckedCount ' + IntToStr(FList.CheckedCount) +
    ' of ' + IntToStr(FList.Items.Count) + ' items, ' + vLast;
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
  lblExport.Caption := vNames;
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
  vStart := GetTickCount;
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
  lblStatus.Caption := IntToStr(CS_BIG_COUNT) + ' items loaded in ' +
    IntToStr(GetTickCount - vStart) + ' ms, ' + lblStatus.Caption;
end;

procedure TFormMain.chkOptionClick(Sender: TObject);
begin
  if FUpdating then
    Exit;
  FList.ShowCheckAll := chkCheckAll.Checked;
  FList.ShowFilter := chkFilter.Checked;
  FList.AllowGrayed := chkGrayed.Checked;
end;

```

