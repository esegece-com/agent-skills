# TsgcChartRenderer - Example

Extracted from `ServiceMain.pas` in the **Charts/Delphi/HeadlessService** demo: the interface `uses` clause, the `TsgcChartRenderer` instance declarations and the routines that use them.

API reference: [TsgcChartRenderer](../reference/api/TsgcChartRenderer.md)
Source demo: `Charts/Delphi/HeadlessService` (file `ServiceMain.pas`)

```pascal
uses
  Windows, SysUtils, Classes, SvcMgr,
  // sgc
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Renderer;

    FRenderer: TsgcChartRenderer;

procedure TsgcChartsHeadlessService.ServiceStart(Sender: TService;
  var Started: Boolean);
begin
  FOutputFolder := ExtractFilePath(ParamStr(0)) + 'output\';
  ForceDirectories(FOutputFolder);
  FChart := TsgcChart.Create(nil);
  FChart.Title.Text := 'sgcCharts headless service';
  FChart.Legend.Visible := False;
  FSeries := TsgcChartSeries_Line.Create(FChart);
  FSeries.Title := 'Value';
  FSeries.Capacity := 1000;
  FSeries.Chart := FChart;
  FRenderer := TsgcChartRenderer.Create(nil);
  FRenderer.Width := 800;
  FRenderer.Height := 400;
  FRenderer.Chart := FChart;
  FValue := 50;
  Randomize;
  Started := True;
end;

procedure TsgcChartsHeadlessService.ServiceStop(Sender: TService;
  var Stopped: Boolean);
begin
  FreeAndNil(FRenderer);
  FreeAndNil(FChart);
  Stopped := True;
end;

procedure TsgcChartsHeadlessService.DoRenderChart;
begin
  FValue := FValue + (Random - 0.5) * 10;
  FSeries.AddY(FValue);
  FRenderer.RenderToPNGFile(FOutputFolder + 'chart.png');
end;

```

