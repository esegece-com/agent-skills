# TsgcChartTableLink - Example

Extracted from `frmMain.pas` in the **PivotGrid/Delphi/GridToPivotToChart** demo: the interface `uses` clause, the `TsgcChartTableLink` instance declarations and the routines that use them.

API reference: [TsgcChartTableLink](../reference/api/TsgcChartTableLink.md)
Source demo: `PivotGrid/Delphi/GridToPivotToChart` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Math, Variants,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Table, sgcGrid_Columns, sgcGrid_Data,
  sgcGrid_VCL, sgcPivotGrid_Types, sgcPivotGrid_Fields, sgcPivotGrid_Engine,
  sgcPivotGrid_Source_Table, sgcPivotGrid_VCL,
  // sgcCharts
  sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series, sgcCharts_TableLink,
  sgcCharts_VCL;

    TableLink: TsgcChartTableLink;

function TFormMain.DoSeriesOf(const aChannel: string): TsgcChartSeries_Bar;
var
  i: Integer;
begin
  // the table link titles each series after its value column
  Result := nil;
  for i := 0 to TableLink.SeriesCount - 1 do
    if (TableLink.Series[i].Title = aChannel + CS_SALES_COLUMN) and
      (TableLink.Series[i] is TsgcChartSeries_Bar) then
    begin
      Result := TsgcChartSeries_Bar(TableLink.Series[i]);
      Exit;
    end;
end;

procedure TFormMain.DoRunChecks;
var
  vTable: IsgcUITable;
  vRegion, vChannel: string;
  vRow, vCol, i, j, vCount: Integer;
  vOld, vSales: Double;
  vAllBars: Boolean;
begin
  DoCheck('the pivot source reads the grid into the pivot grid',
    (PivotSource.Table = Grid) and (PivotSource.Engine = PivotGrid.Pivot));
  DoCheck('the pivot holds the 240 grid rows',
    PivotGrid.Pivot.SourceRowCount = CS_ORDERS);
  DoCheck('the pivot cells add up to the sales of the grid',
    Abs(DoPivotSum - DoGridSales) < 0.01);
  DoCheck('the pivot result has a Region column and one column per channel',
    Supports(PivotGrid, IsgcUITable, vTable) and (vTable.TableColCount = 4) and
    (DoPivotCol('Online') = 1) and (DoPivotCol('Retail') = 3));
  // every bar is the pivot cell of its region and channel
  vAllBars := True;
  for j := 0 to Length(CS_CHANNELS) - 1 do
    for i := 0 to Length(CS_REGIONS) - 1 do
    begin
      vRow := DoPivotRow(CS_REGIONS[i]);
      vCol := DoPivotCol(CS_CHANNELS[j]);
      if not DoWaitChart(DoSeriesOf(CS_CHANNELS[j]), vRow,
        DoPivotValue(vRow, vCol), 3000) then
        vAllBars := False;
    end;
  DoCheck('the table link creates one bar series per channel column',
    (TableLink.Table = PivotGrid) and (TableLink.SeriesCount = 3) and
    (DoSeriesOf('Online') <> nil) and (DoSeriesOf('Partner') <> nil) and
    (DoSeriesOf('Retail') <> nil));
  DoCheck('each bar series has one bar per region',
    (DoPointCount(DoSeriesOf('Online')) = Length(CS_REGIONS)) and
    (DoPointCount(DoSeriesOf('Partner')) = Length(CS_REGIONS)) and
    (DoPointCount(DoSeriesOf('Retail')) = Length(CS_REGIONS)));
  DoCheck('every bar equals its pivot cell', vAllBars);
  DoCheck('the X axis categories are the regions of the pivot',
    (TableLink.Categories.Count = Length(CS_REGIONS)) and
    (DoPivotRow(TableLink.Categories[0]) = 0) and
    (DoPivotRow(TableLink.Categories[Length(CS_REGIONS) - 1])
    = Length(CS_REGIONS) - 1));
  // an edit of the grid reaches the pivot and the chart
  vRegion := VarToStr(Grid.Data.StoreCells[0, 1]);
  vChannel := VarToStr(Grid.Data.StoreCells[0, 2]);
  vSales := Grid.Data.StoreCells[0, 5];
  vRow := DoPivotRow(vRegion);
  vCol := DoPivotCol(vChannel);
  vOld := DoPivotValue(vRow, vCol);
  Grid.Data.UpdateCell(Grid.Data.StoreKeyOf(0), 'Sales', vSales + 1000);
  DoCheck('a Sales edit in the grid moves the bar of its region and channel',
    DoWaitChart(DoSeriesOf(vChannel), vRow, vOld + 1000, 3000));
  DoCheck('the pivot cell follows the edit',
    Abs(DoPivotValue(vRow, vCol) - (vOld + 1000)) < 0.005);
  // a new order
  vRow := DoPivotRow('Oceania');
  vCol := DoPivotCol('Online');
  vOld := DoPivotValue(vRow, vCol);
  if IsNan(vOld) then
    vOld := 0;
  vCount := Grid.Data.RowCount;
  DoAddOrder('Oceania', 'Online', 'Laptop', 2, 2400);
  DoCheck('a new grid row adds 2,400 to the Oceania Online bar',
    DoWaitChart(DoSeriesOf('Online'), vRow, vOld + 2400, 3000));
  DoCheck('the pivot reloads the new row',
    PivotGrid.Pivot.SourceRowCount = vCount + 1);
  // Randomize changes every row in one update
  btnRandomizeClick(nil);
  vRow := DoPivotRow(CS_REGIONS[0]);
  DoCheck('Randomize reloads the pivot and the chart once more',
    DoWaitChart(DoSeriesOf('Online'), vRow, DoPivotValue(vRow,
    DoPivotCol('Online')), 3000) and (Abs(DoGridSales - DoPivotSum) < 0.01));
end;

```

