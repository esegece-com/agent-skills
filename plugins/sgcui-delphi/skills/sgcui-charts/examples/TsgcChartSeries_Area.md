# TsgcChartSeries_Area - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/Themes** demo: the interface `uses` clause, the `TsgcChartSeries_Area` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Area](../reference/api/TsgcChartSeries_Area.md)
Source demo: `Charts/Delphi/Themes` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgc
  sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series, sgcCharts_VCL,
  sgcUICore_Print
{$IFNDEF SGC_COMMUNITY}
  // PDF export through the sgcUIPDF bridge (needs sgcPDF)
  , sgcUIPDF_Export
{$ENDIF}
  ;

    serLightArea: TsgcChartSeries_Area;
    serDarkArea: TsgcChartSeries_Area;

procedure TFormMain.DoLoadData;
var
  i: Integer;
  vRevenue, vForecast: Double;
begin
  // the same 24 months in both charts
  for i := 1 to 24 do
  begin
    vRevenue := 40 + i * 2.5 + 12 * Sin(i * 0.8);
    vForecast := 38 + i * 2.7;
    serLightArea.AddXY(i, vRevenue);
    serLightLine.AddXY(i, vForecast);
    serDarkArea.AddXY(i, vRevenue);
    serDarkLine.AddXY(i, vForecast);
  end;
end;

```

