# TsgcChartSeries_MACD - Example

Extracted from `MKT_Mod_Chart.pas` in the **Suite/Delphi/Markets** demo: the interface `uses` clause, the `TsgcChartSeries_MACD` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_MACD](../reference/api/TsgcChartSeries_MACD.md)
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

    serMACD: TsgcChartSeries_MACD;

procedure TModChart.DoSetPanes;
begin
  chtAnalysisData.BeginUpdate;
  try
    chtAnalysisData.Panes.Find('Volume').Visible := FItVolume.Down;
    chtAnalysisData.Panes.Find('RSI').Visible := FItRSI.Down;
    chtAnalysisData.Panes.Find('MACD').Visible := FItMACD.Down;
    chtAnalysisData.FindAxis('Volume').Visible := FItVolume.Down;
    chtAnalysisData.FindAxis('RSI').Visible := FItRSI.Down;
    chtAnalysisData.FindAxis('MACD').Visible := FItMACD.Down;
    serVolume.Visible := FItVolume.Down;
    serRSI.Visible := FItRSI.Down;
    serMACD.Visible := FItMACD.Down;
  finally
    chtAnalysisData.EndUpdate;
  end;
end;

```

