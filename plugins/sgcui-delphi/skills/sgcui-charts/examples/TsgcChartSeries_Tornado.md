# TsgcChartSeries_Tornado - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/BulletSankeySunburstTornado** demo: the interface `uses` clause, the `TsgcChartSeries_Tornado` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Tornado](../reference/api/TsgcChartSeries_Tornado.md)
Source demo: `Charts/Delphi/BulletSankeySunburstTornado` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_Series_Category, sgcCharts_Series_Bullet, sgcCharts_Series_Sankey,
  sgcCharts_Series_Sunburst, sgcCharts_Series_Tornado, sgcCharts_VCL;

    serPyramid: TsgcChartSeries_Tornado;
    serSensitivity: TsgcChartSeries_Tornado;

procedure TFormMain.DoLoadTornado;
var
  i: Integer;
begin
  // the population pyramid: Baseline 0, the left values grow to the left;
  // the value axis shows absolute labels and the category texts sit in the
  // centre gap
  chPyramid.Axes[1].AxisType := catCategory;
  chPyramid.Axes[1].Visible := False;
  chPyramid.Axes[0].LabelFormat := '0;0';
  serPyramid.AddPair('0-9', 41, 39);
  serPyramid.AddPair('10-19', 44, 42);
  serPyramid.AddPair('20-29', 50, 48);
  serPyramid.AddPair('30-39', 56, 55);
  serPyramid.AddPair('40-49', 62, 61);
  serPyramid.AddPair('50-59', 58, 59);
  serPyramid.AddPair('60-69', 46, 50);
  serPyramid.AddPair('70-79', 30, 37);
  serPyramid.AddPair('80+', 13, 22);
  // the sensitivity tornado: the low and the high case of every input around
  // the base case
  chSensitivity.Axes[1].AxisType := catCategory;
  serSensitivity.Baseline := CS_NPV_BASE;
  for i := 0 to CS_DRIVER_COUNT - 1 do
    serSensitivity.AddPair(CS_DRIVERS[i], CS_DRIVER_LOW[i], CS_DRIVER_HIGH[i]);
end;

procedure TFormMain.chkBaselineClick(Sender: TObject);
begin
  // Baseline <> 0: the bars start at the base case; Baseline = 0: the low
  // case is drawn to the left of zero, like a pyramid
  if chkBaseline.Checked then
    serSensitivity.Baseline := CS_NPV_BASE
  else
    serSensitivity.Baseline := 0;
end;

procedure TFormMain.chkSortClick(Sender: TObject);
begin
  serSensitivity.SortBySpan := chkSort.Checked;
end;

```

