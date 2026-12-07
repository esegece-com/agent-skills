# TsgcChartSeries_Bar - Example

Extracted from `uChartSetup.pas` in the **Charts/Delphi/00.QuickStart/02.ChartSetup** demo: the interface `uses` clause, the `TsgcChartSeries_Bar` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Bar](../reference/api/TsgcChartSeries_Bar.md)
Source demo: `Charts/Delphi/00.QuickStart/02.ChartSetup` (file `uChartSetup.pas`)

```pascal
uses
  Classes, Controls, Forms,
  // sgc
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_VCL;

    serLastYear: TsgcChartSeries_Bar;
    serThisYear: TsgcChartSeries_Bar;

procedure TfrmChartSetup.FormCreate(Sender: TObject);
var
  i: Integer;
begin
  { BeginUpdate and EndUpdate bracket many changes, so the chart is painted
    once at the end and not after every point. }
  Chart.BeginUpdate;
  try
    for i := 0 to 11 do
    begin
      serLastYear.AddY(CS_LAST_YEAR[i]);
      serThisYear.AddY(CS_THIS_YEAR[i]);
      serTarget.AddY(CS_TARGET[i]);
    end;
  finally
    Chart.EndUpdate;
  end;
end;

```

