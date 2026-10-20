# TsgcFMXPivotGrid - Example

Extracted from `frmMain.pas` in the **PivotGrid/Delphi/SalesPivotFMX** demo: the interface `uses` clause, the `TsgcFMXPivotGrid` instance declarations and the routines that use them.

API reference: [TsgcFMXPivotGrid](../reference/api/TsgcFMXPivotGrid.md)
Source demo: `PivotGrid/Delphi/SalesPivotFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes, System.Math,
  System.IOUtils, FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics,
  FMX.StdCtrls, FMX.Objects, FMX.Layouts, FMX.Controls.Presentation,
  FMX.TabControl,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcPivotGrid_Types,
  sgcPivotGrid_Result, sgcPivotGrid_Fields, sgcPivotGrid_Format,
  sgcPivotGrid_Engine, sgcPivotGrid_FMX, sgcPivotGrid_FieldList,
  sgcPivotGrid_FieldList_FMX, sgcUICore_AI, sgcUICore_AI_FMX,
  sgcPivotGrid_AI, sgcPivotGrid_ChartTable, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_Series_Pie, sgcCharts_TableLink, sgcCharts_FMX, sgcCharts_Editor,
  sgcCharts_Editor_FMX;

    Grid: TsgcFMXPivotGrid;

procedure TFormMain.DoCreateLayout;
var
  vField: TsgcPivotField;
  vRule: TsgcPivotFormatRule;
begin
  Grid.Pivot.BeginUpdate;
  try
    Grid.Pivot.ClearLayout;
    // rows: Region > Country, the regions ordered by their sales
    FRegionField := Grid.Pivot.AddField('Region', pvaRow);
    FRegionField.SortBy := pvsValue;
    FRegionField.SortOrder := pvoDescending;
    Grid.Pivot.AddField('Country', pvaRow);
    // columns: the same Date field grouped by Year > Quarter > Month
    vField := Grid.Pivot.AddField('Date', pvaColumn, pvdYear);
    vField.Caption := 'Year';
    vField := Grid.Pivot.AddField('Date', pvaColumn, pvdQuarter);
    vField.Caption := 'Quarter';
    // the months stay hidden until a quarter is expanded
    vField.Expanded := False;
    vField := Grid.Pivot.AddField('Date', pvaColumn, pvdMonth);
    vField.Caption := 'Month';
    // filter area: every channel until the field list filters it
    FChannelField := Grid.Pivot.AddField('Channel', pvaFilter);
    vField := Grid.Pivot.AddDataField('Sales', pvfSum);
    vField.Caption := 'Sales';
    vField.DisplayFormat := '#,##0';
  finally
    Grid.Pivot.EndUpdate;
  end;
  // a two colour scale from transparent to green on the member cells
  Grid.FormatRules.Clear;
  vRule := Grid.FormatRules.Add;
  vRule.Kind := pvrColorScale;
  vRule.Measure := 0;
  vRule.MinColor := 0;
  vRule.MaxColor := sgcUIARGB($FF, $63, $BE, $7B);
  vRule.Scope := [pveCells];
end;

procedure TFormMain.DoLoadSales;
var
  i, j, vCountry, vProduct, vQty, vWeight, vPick: Integer;
  vDate: TDateTime;
  vSales: Double;
  vChannel: string;
begin
  FSeed := 2026;
  FTotalSales := 0;
  FOnlineSales := 0;
  vWeight := 0;
  for j := Low(CS_WEIGHTS) to High(CS_WEIGHTS) do
    Inc(vWeight, CS_WEIGHTS[j]);
  FLoadTime := TThread.GetTickCount;
  Grid.Pivot.BeginLoad(True);
  try
    Grid.Pivot.DefineColumn('Region', pvtText);
    Grid.Pivot.DefineColumn('Country', pvtText);
    Grid.Pivot.DefineColumn('Product', pvtText);
    Grid.Pivot.DefineColumn('Channel', pvtText);
    Grid.Pivot.DefineColumn('Date', pvtDateTime);
    Grid.Pivot.DefineColumn('Quantity', pvtInteger);
    Grid.Pivot.DefineColumn('Sales', pvtFloat);
    for i := 1 to CS_ROWS do
    begin
      vPick := DoRandom(vWeight);
      vCountry := 0;
      while vPick >= CS_WEIGHTS[vCountry] do
      begin
        Dec(vPick, CS_WEIGHTS[vCountry]);
        Inc(vCountry);
      end;
      vProduct := DoRandom(Length(CS_PRODUCTS));
      vQty := 1 + DoRandom(10);
      vSales := Round(vQty * CS_PRICES[vProduct] * (90 + DoRandom(21))) / 100;
      vDate := EncodeDate(2024, 1, 1) + DoRandom(1096);
      vChannel := CS_CHANNELS[DoRandom(Length(CS_CHANNELS))];
      FTotalSales := FTotalSales + vSales;
      if vChannel = 'Online' then
        FOnlineSales := FOnlineSales + vSales;
      Grid.Pivot.AppendRow([CS_REGIONS[CS_REGION_OF[vCountry]],
        CS_COUNTRIES[vCountry], CS_PRODUCTS[vProduct], vChannel, vDate, vQty,
        vSales]);
    end;
  finally
    // one recalculation, at the outermost EndLoad
    Grid.Pivot.EndLoad;
  end;
  FLoadTime := TThread.GetTickCount - FLoadTime;
end;

procedure TFormMain.DoApplyTheme(aTheme: TsgcUITheme);
begin
  // the grid, the field lists, the chart and the FireMonkey controls
  Grid.Theme := aTheme;
  FieldList.Theme := aTheme;
  ChartFields.Theme := aTheme;
  Chart.Theme := aTheme;
  QueryBar.Theme := aTheme;
  sgcUIApplyThemeFMX(rctRoot, aTheme, True);
  chkDark.IsChecked := aTheme = utDark;
end;

function TFormMain.DoItemCount(aAxis: TsgcPivotAxisKind): Integer;
begin
  Result := 0;
  Grid.Pivot.Lock;
  try
    if Grid.Pivot.Result <> nil then
      Result := Grid.Pivot.Result.ItemCount(aAxis);
  finally
    Grid.Pivot.Unlock;
  end;
end;

procedure TFormMain.DoShowInfo;
begin
  lblInfo.Text := Format('%s source rows loaded and calculated in %d ms, ' +
    '%d rows x %d columns shown. Drag with a finger, or use the wheel and ' +
    'the scroll bars, to scroll.', [FormatFloat('#,##0',
    Grid.Pivot.SourceRowCount), FLoadTime, DoItemCount(pvxRows),
    DoItemCount(pvxColumns)]);
end;

function TFormMain.DoGrandTotal: Double;
var
  vResult: TsgcPivotResult;
  vRow, vCol: Integer;
begin
  Result := NaN;
  Grid.Pivot.Lock;
  try
    vResult := Grid.Pivot.Result;
    if vResult = nil then
      Exit;
    vRow := DoFindGrandTotal(vResult, pvxRows);
    vCol := DoFindGrandTotal(vResult, pvxColumns);
    if (vRow < 0) or (vCol < 0) or not vResult.RawValue(vRow,
      vCol * vResult.MeasureCount, Result) then
      Result := NaN;
  finally
    Grid.Pivot.Unlock;
  end;
end;

function TFormMain.DoFirstRegion: string;
var
  vResult: TsgcPivotResult;
  vItem: TsgcPivotItem;
  i: Integer;
begin
  Result := '';
  Grid.Pivot.Lock;
  try
    vResult := Grid.Pivot.Result;
    if vResult = nil then
      Exit;
    for i := 0 to vResult.ItemCount(pvxRows) - 1 do
    begin
      vItem := vResult.Item(pvxRows, i);
      if (vItem.Kind = pvkMember) and (vItem.Level = 0) then
      begin
        Result := vResult.NodeLabel(pvxRows, vItem.Node);
        Exit;
      end;
    end;
  finally
    Grid.Pivot.Unlock;
  end;
end;

procedure TFormMain.btnExpandColsClick(Sender: TObject);
begin
  Grid.Pivot.ExpandAll(pvxColumns);
  DoShowInfo;
end;

procedure TFormMain.btnCollapseColsClick(Sender: TObject);
begin
  Grid.Pivot.CollapseAll(pvxColumns);
  DoShowInfo;
end;

procedure TFormMain.btnExpandRowsClick(Sender: TObject);
begin
  Grid.Pivot.ExpandAll(pvxRows);
  DoShowInfo;
end;

procedure TFormMain.btnCollapseRowsClick(Sender: TObject);
begin
  Grid.Pivot.CollapseAll(pvxRows);
  DoShowInfo;
end;

procedure TFormMain.btnPNGClick(Sender: TObject);
begin
  // the whole view, not only the visible part
  Grid.SaveToPNG(DoFileName('.png'));
  lblInfo.Text := 'Saved ' + DoFileName('.png');
end;

procedure TFormMain.GridExpandChange(Sender: TObject; aAxis: TsgcPivotAxisKind;
  aItem: Integer);
begin
  DoShowInfo;
end;

procedure TFormMain.DoFindFields;
var
  i: Integer;
begin
  // an answer replaces the layout and its fields: find the Region row field
  // (sort check box) and the Channel filter field again, nil when absent
  FRegionField := nil;
  FChannelField := nil;
  for i := 0 to Grid.Pivot.Fields.AreaCount(pvaRow) - 1 do
    if SameText(Grid.Pivot.Fields.FieldAt(pvaRow, i).FieldName, 'Region') then
      FRegionField := Grid.Pivot.Fields.FieldAt(pvaRow, i);
  for i := 0 to Grid.Pivot.Fields.AreaCount(pvaFilter) - 1 do
    if SameText(Grid.Pivot.Fields.FieldAt(pvaFilter, i).FieldName, 'Channel')
    then
      FChannelField := Grid.Pivot.Fields.FieldAt(pvaFilter, i);
end;

procedure TFormMain.DoFormatValues;
var
  i: Integer;
  vField: TsgcPivotField;
begin
  // an answer carries no number formats: the values without one get a
  // thousands separator
  Grid.Pivot.BeginUpdate;
  try
    for i := 0 to Grid.Pivot.Fields.AreaCount(pvaData) - 1 do
    begin
      vField := Grid.Pivot.Fields.FieldAt(pvaData, i);
      if vField.DisplayFormat = '' then
        vField.DisplayFormat := '#,##0.##';
    end;
  finally
    Grid.Pivot.EndUpdate;
  end;
end;

{ ... truncated, see the full demo at PivotGrid/Delphi/SalesPivotFMX/frmMain.pas }
```

