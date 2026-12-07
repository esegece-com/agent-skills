# TsgcChartSeries_Area - Example

Extracted from `uChartLiveFeed.pas` in the **Charts/Delphi/00.QuickStart/03.ChartLiveFeed** demo: the interface `uses` clause, the `TsgcChartSeries_Area` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Area](../reference/api/TsgcChartSeries_Area.md)
Source demo: `Charts/Delphi/00.QuickStart/03.ChartLiveFeed` (file `uChartLiveFeed.pas`)

```pascal
uses
  Classes, SysUtils, Controls, Forms, StdCtrls, ExtCtrls,
  // sgc
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_VCL;

    serMemory: TsgcChartSeries_Area;

procedure TfrmChartLiveFeed.DoAddReading;
var
  vX: Double;
begin
  { a simulated reading: the last value plus a small random step }
  FCPU := DoClamp(FCPU + (Random - 0.5) * 12, 5, 95);
  FMemory := DoClamp(FMemory + (Random - 0.5) * 3, 40, 80);
  vX := FTick * CS_STEP;
  Inc(FTick);
  { one point per series. With TimeWindow set, the bottom axis follows the
    newest X, and Capacity drops the oldest points when the buffer is
    full. }
  serCPU.AddXY(vX, FCPU);
  serMemory.AddXY(vX, FMemory);
  lblLast.Caption := Format('Second %.1f   CPU %.0f %%   Memory %.0f %%',
    [vX, FCPU, FMemory]);
end;

```

