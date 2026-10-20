# TsgcVCLPivotGrid - Example

Extracted from `frmMain.pas` in the **PivotGrid/Delphi/AdvancedPivot** demo: the interface `uses` clause, the `TsgcVCLPivotGrid` instance declarations and the routines that use them.

API reference: [TsgcVCLPivotGrid](../reference/api/TsgcVCLPivotGrid.md)
Source demo: `PivotGrid/Delphi/AdvancedPivot` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Math,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcPivotGrid_Types, sgcPivotGrid_Result, sgcPivotGrid_Fields,
  sgcPivotGrid_Engine, sgcPivotGrid_VCL, sgcPivotGrid_FieldList_VCL;

    Grid: TsgcVCLPivotGrid;

procedure TFormMain.DoLoadData;
var
  i, vProduct, vQty: Integer;
  vRevenue, vCost: Double;
begin
  FSeed := 42;
  FRevenue := 0;
  FCost := 0;
  Grid.Pivot.BeginLoad(True);
  try
    Grid.Pivot.DefineColumn('Region', pvtText);
    Grid.Pivot.DefineColumn('Product', pvtText);
    Grid.Pivot.DefineColumn('Date', pvtDateTime);
    Grid.Pivot.DefineColumn('Revenue', pvtFloat);
    Grid.Pivot.DefineColumn('Cost', pvtFloat);
    for i := 1 to CS_ROWS do
    begin
      // the first products sell more often
      vProduct := DoRandom(1 + DoRandom(Length(CS_PRODUCTS)));
      vQty := 1 + DoRandom(40);
      vRevenue := Round(vQty * (2 + vProduct * 0.35) * 100) / 100;
      vCost := Round(vRevenue * (55 + DoRandom(30))) / 100;
      FRevenue := FRevenue + vRevenue;
      FCost := FCost + vCost;
      Grid.Pivot.AppendRow([CS_REGIONS[DoRandom(Length(CS_REGIONS))],
        CS_PRODUCTS[vProduct], EncodeDate(2024, 1, 1) + DoRandom(1096),
        vRevenue, vCost]);
    end;
  finally
    Grid.Pivot.EndLoad;
  end;
end;

procedure TFormMain.DoCreateLayout;
var
  vField: TsgcPivotField;
  vCalc: TsgcPivotCalculatedField;
begin
  Grid.Pivot.BeginUpdate;
  try
    Grid.Pivot.ClearLayout;
    Grid.Pivot.CalculatedFields.Clear;
    // a calculated field is a Double column evaluated per source row
    vCalc := Grid.Pivot.CalculatedFields.Add;
    vCalc.Name := 'Profit';
    vCalc.Expression := '[Revenue] - [Cost]';
    // the 10 products with the largest revenue, the rest in Others
    vField := Grid.Pivot.AddField('Product', pvaRow);
    vField.SortBy := pvsValue;
    vField.SortOrder := pvoDescending;
    vField.SortMeasure := 0;
    vField.TopN := 10;
    vField.TopNOthers := True;
    vField := Grid.Pivot.AddField('Date', pvaColumn, pvdYear);
    vField.Caption := 'Year';
    // a calculated item: one more Year column computed per cell from the
    // aggregated values of the years it names
    vField.CalculatedItems.Add(CS_CALC_ITEM, CS_CALC_FORMULA);
    Grid.Pivot.AddField('Region', pvaFilter);
    vField := Grid.Pivot.AddDataField('Revenue', pvfSum);
    vField.Caption := 'Revenue';
    vField.DisplayFormat := '#,##0';
    vField := Grid.Pivot.AddDataField('Profit', pvfSum);
    vField.Caption := 'Profit';
    vField.DisplayFormat := '#,##0';
    // the same Revenue column once more, shown as a share of the total
    vField := Grid.Pivot.AddDataField('Revenue', pvfSum);
    vField.ShowAs := pvwPercentOfGrandTotal;
    vField.Caption := CS_SHOW_AS_CAPTIONS[3];
  finally
    Grid.Pivot.EndUpdate;
  end;
end;

function TFormMain.DoProductField: TsgcPivotField;
var
  i: Integer;
begin
  Result := nil;
  for i := 0 to Grid.Pivot.Fields.Count - 1 do
    if SameText(Grid.Pivot.Fields.Items[i].FieldName, 'Product') and
      (Grid.Pivot.Fields.Items[i].Area = pvaRow) then
    begin
      Result := Grid.Pivot.Fields.Items[i];
      Exit;
    end;
end;

function TFormMain.DoShareField: TsgcPivotField;
begin
  // the third data field
  Result := Grid.Pivot.Fields.FieldAt(pvaData, 2);
end;

procedure TFormMain.DoApplyShowAs;
var
  vField: TsgcPivotField;
  vIndex: Integer;
begin
  vField := DoShareField;
  vIndex := cboShowAs.ItemIndex;
  if (vField = nil) or (vIndex < 0) then
    Exit;
  Grid.Pivot.BeginUpdate;
  try
    vField.ShowAs := CS_SHOW_AS[vIndex];
    // running total and difference go along the years, rank down the
    // products
    if vField.ShowAs = pvwRank then
      vField.ShowAsAxis := pvxRows
    else
      vField.ShowAsAxis := pvxColumns;
    vField.ShowAsBaseItem := '';
    vField.Caption := CS_SHOW_AS_CAPTIONS[vIndex];
  finally
    Grid.Pivot.EndUpdate;
  end;
end;

procedure TFormMain.DoApplyTopN;
var
  vField: TsgcPivotField;
begin
  vField := DoProductField;
  if (vField = nil) or (cboTopN.ItemIndex < 0) then
    Exit;
  Grid.Pivot.BeginUpdate;
  try
    vField.TopN := CS_TOP_N[cboTopN.ItemIndex];
    vField.TopNOthers := chkOthers.Checked;
  finally
    Grid.Pivot.EndUpdate;
  end;
end;

procedure TFormMain.DoSyncControls;
var
  vField: TsgcPivotField;
  i: Integer;
begin
  // the controls follow the layout, for example after Load layout
  FSyncing := True;
  try
    vField := DoShareField;
    if vField <> nil then
      for i := Low(CS_SHOW_AS) to High(CS_SHOW_AS) do
        if CS_SHOW_AS[i] = vField.ShowAs then
          cboShowAs.ItemIndex := i;
    vField := DoProductField;
    if vField <> nil then
    begin
      cboTopN.ItemIndex := 0;
      for i := Low(CS_TOP_N) to High(CS_TOP_N) do
        if CS_TOP_N[i] = vField.TopN then
          cboTopN.ItemIndex := i;
      chkOthers.Checked := vField.TopNOthers;
    end;
  finally
    FSyncing := False;
  end;
  lblInfo.Caption := Format('%s rows. Profit is the calculated field ' +
    '[Revenue] - [Cost]. Drag fields in the list on the left, then Save ' +
    'layout and Load layout to restore them.',
    [FormatFloat('#,##0', Grid.Pivot.SourceRowCount)]);
end;

procedure TFormMain.btnExportXLSXClick(Sender: TObject);
begin
  // the current view with the column widths of the grid
  Grid.SaveToXLSX(DoXLSXFileName, 'Pivot');
  lblInfo.Caption := 'Exported ' + DoXLSXFileName;
end;

procedure TFormMain.btnSaveClick(Sender: TObject);
begin
  // the layout of the engine plus the column widths of the grid
  Grid.SaveLayoutToFile(DoFileName);
  lblInfo.Caption := 'Saved ' + DoFileName;
end;

procedure TFormMain.btnLoadClick(Sender: TObject);
begin
  if not FileExists(DoFileName) then
  begin
    lblInfo.Caption := 'Click Save layout first';
    Exit;
  end;
  Grid.LoadLayoutFromFile(DoFileName);
  DoSyncControls;
  lblInfo.Caption := 'Loaded ' + DoFileName;
end;

procedure TFormMain.btnClearClick(Sender: TObject);
begin
  Grid.Pivot.BeginUpdate;
  try
    Grid.Pivot.ClearLayout;
    Grid.Pivot.CalculatedFields.Clear;
  finally
    Grid.Pivot.EndUpdate;
  end;
  lblInfo.Caption := 'Layout cleared, click Load layout to restore it';
end;

function TFormMain.DoGrandTotal(aMeasure: Integer; aDisplay: Boolean): Double;
var
  vResult: TsgcPivotResult;
  vRow, vCol: Integer;
  vFound: Boolean;
begin
  // aDisplay: the value after show values as, else the raw total
  Result := NaN;
  Grid.Pivot.Lock;
  try
    vResult := Grid.Pivot.Result;
    if vResult = nil then
      Exit;
    vRow := DoFindGrandTotal(vResult, pvxRows);
    vCol := DoFindGrandTotal(vResult, pvxColumns);
    if (vRow < 0) or (vCol < 0) then
      Exit;
    vCol := vCol * vResult.MeasureCount + aMeasure;
    if aDisplay then
      vFound := vResult.CellValue(vRow, vCol, Result)
    else
      vFound := vResult.RawValue(vRow, vCol, Result);
    if not vFound then
      Result := NaN;
  finally
    Grid.Pivot.Unlock;
  end;
end;

{ ... truncated, see the full demo at PivotGrid/Delphi/AdvancedPivot/frmMain.pas }
```

