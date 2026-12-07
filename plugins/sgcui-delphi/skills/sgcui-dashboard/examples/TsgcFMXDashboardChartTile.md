# TsgcFMXDashboardChartTile - Example

Extracted from `uDashSalesApp.pas` in the **Dashboard/FMX/00.QuickStart/05.DashSalesApp** demo: the interface `uses` clause, the `TsgcFMXDashboardChartTile` instance declarations and the routines that use them.

API reference: [TsgcFMXDashboardChartTile](../reference/api/TsgcFMXDashboardChartTile.md)
Source demo: `Dashboard/FMX/00.QuickStart/05.DashSalesApp` (file `uDashSalesApp.pas`)

```pascal
uses
{$IFDEF MSWINDOWS}
  Winapi.Windows, Winapi.ShellAPI,
{$ENDIF}
{$IFDEF LINUX}
  Posix.Stdlib,
{$ENDIF}
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Controls.Presentation, FMX.ListBox, FMX.Layouts, System.SysUtils,
  System.Classes, FMX.Controls, FMX.Forms, FMX.StdCtrls, FMX.Dialogs,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcDashboard_Data, sgcDashboard_KPI,
  sgcDashboard_KPI_FMX, sgcDashboard_FMX, sgcDashboardCharts_Tile_FMX;

    tileRegions: TsgcFMXDashboardChartTile;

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

