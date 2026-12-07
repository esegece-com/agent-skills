# TsgcFMXDashboardGaugeTile - Example

Extracted from `frmMain.pas` in the **Dashboard/FMX/Designer** demo: the interface `uses` clause, the `TsgcFMXDashboardGaugeTile` instance declarations and the routines that use them.

API reference: [TsgcFMXDashboardGaugeTile](../reference/api/TsgcFMXDashboardGaugeTile.md)
Source demo: `Dashboard/FMX/Designer` (file `frmMain.pas`)

```pascal
uses
  System.Types, System.UITypes, FMX.Types, FMX.Controls.Presentation,
  FMX.Layouts, System.SysUtils, System.Variants, System.Classes,
  FMX.Graphics, FMX.Controls, FMX.Forms, FMX.Dialogs, FMX.StdCtrls,
  // sgc
  sgcDashboard_Layout, sgcDashboard_Data, sgcDashboard_FMX,
  sgcDashboard_Designer_FMX, sgcCharts_TableLink,
  sgcDashboardCharts_Tile_FMX, sgcDashboardGauges_Tile_FMX,
  sgcDashboardGrid_Tile_FMX, sgcDashboardPivotGrid_Tile_FMX,
  sgcDashboardMaps_Tile_FMX;

  oGauge: TsgcFMXDashboardGaugeTile;

procedure TFormMain.DoCreateTiles;
var
  oChart: TsgcFMXDashboardChartTile;
  oGauge: TsgcFMXDashboardGaugeTile;
  oGrid: TsgcFMXDashboardGridTile;
begin
  // three tiles to start with; the palette adds more
  oChart := TsgcFMXDashboardChartTile.Create(Self);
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

  oGauge := TsgcFMXDashboardGaugeTile.Create(Self);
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

  oGrid := TsgcFMXDashboardGridTile.Create(Self);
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

procedure TFormMain.DoTileAdded(Sender: TObject; aTile: TsgcFMXDashboardTile);
begin
  // a tile added from the palette shows the sales at once; the property list
  // of the panel changes the columns
  // the range of a gauge first: a value bound before it would be clamped
  if aTile is TsgcFMXDashboardGaugeTile then
    TsgcFMXDashboardGaugeTile(aTile).Maximum := 5000;
  if aTile is TsgcFMXDashboardDataTile then
    TsgcFMXDashboardDataTile(aTile).DataSource := FSales;
  if aTile is TsgcFMXDashboardChartTile then
  begin
    aTile.Title := 'Revenue by month';
    TsgcFMXDashboardChartTile(aTile).ArgumentColumn := 'Month';
    TsgcFMXDashboardChartTile(aTile).ValueColumns.Text := 'Revenue';
  end
  else if aTile is TsgcFMXDashboardGaugeTile then
  begin
    aTile.Title := 'Units';
    TsgcFMXDashboardGaugeTile(aTile).ValueColumn := 'Units';
  end
  else if aTile is TsgcFMXDashboardGridTile then
    aTile.Title := 'Sales'
  else if aTile is TsgcFMXDashboardPivotTile then
  begin
    aTile.Title := 'Revenue by region and product';
    TsgcFMXDashboardPivotTile(aTile).RowField := 'Region';
    TsgcFMXDashboardPivotTile(aTile).ColumnField := 'Product';
    TsgcFMXDashboardPivotTile(aTile).ValueField := 'Revenue';
  end
  else if aTile is TsgcFMXDashboardMapTile then
  begin
    aTile.Title := 'Sales by country';
    TsgcFMXDashboardMapTile(aTile).LatitudeColumn := 'Lat';
    TsgcFMXDashboardMapTile(aTile).LongitudeColumn := 'Lon';
    TsgcFMXDashboardMapTile(aTile).LabelColumn := 'Country';
  end;
  DoUpdateStatus;
end;

```

