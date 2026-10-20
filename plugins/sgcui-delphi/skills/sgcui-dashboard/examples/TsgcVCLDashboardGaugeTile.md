# TsgcVCLDashboardGaugeTile - Example

Extracted from `frmMain.pas` in the **Dashboard/Delphi/Designer** demo: the interface `uses` clause, the `TsgcVCLDashboardGaugeTile` instance declarations and the routines that use them.

API reference: [TsgcVCLDashboardGaugeTile](../reference/api/TsgcVCLDashboardGaugeTile.md)
Source demo: `Dashboard/Delphi/Designer` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls{$IF CompilerVersion >= 20}, PngImage{$IFEND},
  // sgc
  sgcDashboard_Layout, sgcDashboard_Data, sgcDashboard_VCL,
  sgcDashboard_Designer_VCL, sgcCharts_TableLink, sgcDashboardCharts_Tile_VCL,
  sgcDashboardGauges_Tile_VCL, sgcDashboardGrid_Tile_VCL,
  sgcDashboardPivotGrid_Tile_VCL, sgcDashboardMaps_Tile_VCL;

  oGauge: TsgcVCLDashboardGaugeTile;

procedure TFormMain.DoCreateTiles;
var
  oChart: TsgcVCLDashboardChartTile;
  oGauge: TsgcVCLDashboardGaugeTile;
  oGrid: TsgcVCLDashboardGridTile;
begin
  // three tiles to start with; the palette adds more
  oChart := TsgcVCLDashboardChartTile.Create(Self);
  oChart.Name := 'tileRegion';
  oChart.Title := 'Revenue by region';
  oChart.Col := 0;
  oChart.Row := 0;
  oChart.ColSpan := 6;
  oChart.RowSpan := 3;
  oChart.Parent := Dashboard;
  oChart.DataSource := FSales;
  oChart.ArgumentColumn := 'Region';
  oChart.ValueColumns.Add('Revenue');

  oGauge := TsgcVCLDashboardGaugeTile.Create(Self);
  oGauge.Name := 'tileGauge';
  oGauge.Title := 'Revenue vs target';
  oGauge.Col := 6;
  oGauge.Row := 0;
  oGauge.ColSpan := 6;
  oGauge.RowSpan := 3;
  oGauge.Parent := Dashboard;
  oGauge.DataSource := FSales;
  oGauge.ValueColumn := 'Revenue';
  oGauge.Maximum := Round(FTotal * 1.25 / 100000) * 100000;

  oGrid := TsgcVCLDashboardGridTile.Create(Self);
  oGrid.Name := 'tileGrid';
  oGrid.Title := 'Sales';
  oGrid.Col := 0;
  oGrid.Row := 3;
  oGrid.ColSpan := 12;
  oGrid.RowSpan := 3;
  oGrid.Parent := Dashboard;
  oGrid.DataSource := FSales;
  oGrid.Columns.CommaText := 'Region,Country,Product,Month,Units,Revenue';
end;

procedure TFormMain.DoTileAdded(Sender: TObject; aTile: TsgcVCLDashboardTile);
begin
  // a tile added from the palette shows the sales at once; the property list
  // of the panel changes the columns
  // the range of a gauge first: a value bound before it would be clamped
  if aTile is TsgcVCLDashboardGaugeTile then
    TsgcVCLDashboardGaugeTile(aTile).Maximum := 5000;
  if aTile is TsgcVCLDashboardDataTile then
    TsgcVCLDashboardDataTile(aTile).DataSource := FSales;
  if aTile is TsgcVCLDashboardChartTile then
  begin
    aTile.Title := 'Revenue by month';
    TsgcVCLDashboardChartTile(aTile).ArgumentColumn := 'Month';
    TsgcVCLDashboardChartTile(aTile).ValueColumns.Text := 'Revenue';
  end
  else if aTile is TsgcVCLDashboardGaugeTile then
  begin
    aTile.Title := 'Units';
    TsgcVCLDashboardGaugeTile(aTile).ValueColumn := 'Units';
  end
  else if aTile is TsgcVCLDashboardGridTile then
    aTile.Title := 'Sales'
  else if aTile is TsgcVCLDashboardPivotTile then
  begin
    aTile.Title := 'Revenue by region and product';
    TsgcVCLDashboardPivotTile(aTile).RowField := 'Region';
    TsgcVCLDashboardPivotTile(aTile).ColumnField := 'Product';
    TsgcVCLDashboardPivotTile(aTile).ValueField := 'Revenue';
  end
  else if aTile is TsgcVCLDashboardMapTile then
  begin
    aTile.Title := 'Sales by country';
    TsgcVCLDashboardMapTile(aTile).LatitudeColumn := 'Lat';
    TsgcVCLDashboardMapTile(aTile).LongitudeColumn := 'Lon';
    TsgcVCLDashboardMapTile(aTile).LabelColumn := 'Country';
  end;
  DoUpdateStatus;
end;

```

