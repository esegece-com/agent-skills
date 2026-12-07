# TsgcVCLDashboardChartTile - Example

Extracted from `uDashSalesApp.pas` in the **Dashboard/Delphi/00.QuickStart/05.DashSalesApp** demo: the interface `uses` clause, the `TsgcVCLDashboardChartTile` instance declarations and the routines that use them.

API reference: [TsgcVCLDashboardChartTile](../reference/api/TsgcVCLDashboardChartTile.md)
Source demo: `Dashboard/Delphi/00.QuickStart/05.DashSalesApp` (file `uDashSalesApp.pas`)

```pascal
uses
  Windows, SysUtils, Classes, Controls, Forms, StdCtrls, ExtCtrls, Dialogs,
  ShellAPI,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcDashboard_Data, sgcDashboard_KPI,
  sgcDashboard_KPI_VCL, sgcDashboard_VCL, sgcDashboardCharts_Tile_VCL;

    tileRegions: TsgcVCLDashboardChartTile;

procedure TfrmDashSalesApp.FormCreate(Sender: TObject);
var
  i: Integer;
begin
  { the data source: a small in-memory table. Columns names its columns,
    AppendRow adds one row with the values in the same order. }
  FSales := TsgcDashboardDataSource.Create(Self);
  FSales.Columns.Add('Region');
  FSales.Columns.Add('Product');
  FSales.Columns.Add('Units');
  FSales.Columns.Add('Revenue');

  { 40 orders to start with, so the dashboard is not empty }
  RandSeed := 2026;
  FOrderNo := 1000;
  for i := 1 to 40 do
    DoNewOrder;

  { link the chart tile to the data: from now on it follows every change }
  tileRegions.DataSource := FSales;
  cbThemeChange(nil);
end;

```

