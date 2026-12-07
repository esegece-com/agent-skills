# TsgcChartSeries_Line - Example

Extracted from `uHelloChart.pas` in the **Charts/Delphi/00.QuickStart/01.HelloChart** demo: the interface `uses` clause, the `TsgcChartSeries_Line` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Line](../reference/api/TsgcChartSeries_Line.md)
Source demo: `Charts/Delphi/00.QuickStart/01.HelloChart` (file `uHelloChart.pas`)

```pascal
uses
  Classes, Controls, Forms,
  // sgc
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_VCL;

    serVisits: TsgcChartSeries_Line;

procedure TfrmHelloChart.FormCreate(Sender: TObject);
var
  i: Integer;
begin
  { one AddXY per point: X is the day (1 to 14), Y the visitors. The chart
    repaints by itself, there is no Refresh to call. }
  for i := Low(CS_VISITS) to High(CS_VISITS) do
    serVisits.AddXY(i + 1, CS_VISITS[i]);
end;

```

