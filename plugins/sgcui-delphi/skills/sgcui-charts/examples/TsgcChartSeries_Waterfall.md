# TsgcChartSeries_Waterfall - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/BusinessCharts** demo: the interface `uses` clause, the `TsgcChartSeries_Waterfall` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Waterfall](../reference/api/TsgcChartSeries_Waterfall.md)
Source demo: `Charts/Delphi/BusinessCharts` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls, Grids, DBGrids, DB, DBClient, MidasLib,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_Series_Business, sgcCharts_Annotation, sgcCharts_DataSource,
  sgcCharts_DataSource_DataSet, sgcCharts_VCL;

    serWaterfall: TsgcChartSeries_Waterfall;

procedure TFormMain.DoFillBusinessCharts;
var
  i, j: Integer;
  vValues: array [0 .. 19] of Double;
begin
  // bubble: X = price, Y = margin %, size = revenue
  for i := 0 to 11 do
    serBubble.AddBubble(10 + i * 8 + DoRandom * 6, 10 + DoRandom * 30,
      50 + DoRandom * 950);
  // box plot: 20 samples per production line, quartiles computed by AddValues
  for i := 0 to 4 do
  begin
    for j := 0 to High(vValues) do
      vValues[j] := 40 + i * 4 + (DoRandom - 0.5) * 20;
    // a few outliers beyond the Tukey fences
    if i = 1 then
      vValues[0] := 85;
    if i = 3 then
      vValues[0] := 10;
    serBox.AddValues(i, vValues);
  end;
  // waterfall: steps, a subtotal and the total
  serWaterfall.AddStep(120);
  serWaterfall.AddStep(45);
  serWaterfall.AddStep(-18);
  serWaterfall.AddSubtotal;
  serWaterfall.AddStep(-70);
  serWaterfall.AddStep(-15);
  serWaterfall.AddTotal;
end;

```

