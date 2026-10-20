# TsgcChartSeries_EMA - Example

Extracted from `MKT_Mod_Chart.pas` in the **Suite/Delphi/Markets** demo: the interface `uses` clause, the `TsgcChartSeries_EMA` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_EMA](../reference/api/TsgcChartSeries_EMA.md)
Source demo: `Suite/Delphi/Markets` (file `MKT_Mod_Chart.pas`)

```pascal
uses
  Windows, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls, ExtCtrls,
  Menus, Math,
  // sgc
  sgcUICore_Theme, sgcUICore_Canvas, sgcCharts_Types, sgcCharts_Axis,
  sgcCharts_Chart,
  sgcCharts_Series, sgcCharts_Series_Financial, sgcCharts_Drawing,
  sgcCharts_Interaction, sgcCharts_VCL, sgcToolbar_Model, sgcToolbar_VCL,
  sgcEditors_VCL, sgcEditors_VCL_Token,
  // demo
  UIDemo_Module, UIDemo_Sim, MKT_Data, MKT_App;

    serEMA: TsgcChartSeries_EMA;

procedure TModChart.DoSetIndicators;
begin
  chtAnalysisData.BeginUpdate;
  try
    serCandles.Visible := FItCandles.Down;
    serCandles.ShowInLegend := FItCandles.Down;
    serOHLC.Visible := FItOHLC.Down;
    serOHLC.ShowInLegend := FItOHLC.Down;
    serOHLC.Title := serCandles.Title;
    serSMA.Visible := FItSMA.Down;
    serSMA.ShowInLegend := FItSMA.Down;
    serEMA.Visible := FItEMA.Down;
    serEMA.ShowInLegend := FItEMA.Down;
    serBoll.Visible := FItBoll.Down;
    serBoll.ShowInLegend := FItBoll.Down;
  finally
    chtAnalysisData.EndUpdate;
  end;
end;

```

