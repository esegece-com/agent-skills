# TsgcChartSeries_StepLine - Example

Extracted from `ERP_Mod_Dashboard.pas` in the **Suite/Delphi/ERP** demo: the interface `uses` clause, the `TsgcChartSeries_StepLine` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_StepLine](../reference/api/TsgcChartSeries_StepLine.md)
Source demo: `Suite/Delphi/ERP` (file `ERP_Mod_Dashboard.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls, Math, DateUtils,
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcUICore_Theme_VCL,
  sgcDashboard_KPI, sgcDashboard_KPI_VCL, sgcDashboard_VCL,
  sgcCharts_Types, sgcCharts_Chart, sgcCharts_Axis, sgcCharts_Series,
  sgcCharts_Series_Category, sgcCharts_Series_Pie, sgcCharts_Interaction,
  sgcCharts_VCL,
  sgcGauges_Types, sgcGauges_Model, sgcGauges_VCL,
  sgcMaps_Classes, sgcMaps_VCL,
  // demo
  ERP_Module, ERP_Data;

    serTarget: TsgcChartSeries_StepLine;

procedure TModDashboard.DoLoadTrend;
var
  i: Integer;
  oAxis: TsgcChartAxis;
begin
  oAxis := chtTrendData.Axes.Items[0];
  oAxis.Categories.BeginUpdate;
  try
    oAxis.Categories.Clear;
    // a label every quarter keeps the axis readable on a narrow tile
    for i := 0 to ERP_MONTHS - 1 do
      if i mod 3 = 0 then
        oAxis.Categories.Add(DoMonthShort(i))
      else
        oAxis.Categories.Add('');
  finally
    oAxis.Categories.EndUpdate;
  end;
  serRevenue.Clear;
  serCost.Clear;
  serTarget.Clear;
  for i := 0 to ERP_MONTHS - 1 do
  begin
    serRevenue.AddXY(i, FMonthRevenue[i] / 1000);
    serCost.AddXY(i, FMonthCost[i] / 1000);
    // the budget: per quarter, the same quarter of last year + 15 %, spread
    // over its three months
    if i >= 12 then
      serTarget.AddXY(i, DoQuarter(i - 12 - (i mod 3)) * CS_TARGET_GROWTH /
        3 / 1000);
  end;
end;

```

