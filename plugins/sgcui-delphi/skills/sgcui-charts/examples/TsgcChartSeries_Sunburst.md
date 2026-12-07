# TsgcChartSeries_Sunburst - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/BulletSankeySunburstTornado** demo: the interface `uses` clause, the `TsgcChartSeries_Sunburst` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Sunburst](../reference/api/TsgcChartSeries_Sunburst.md)
Source demo: `Charts/Delphi/BulletSankeySunburstTornado` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_Series_Category, sgcCharts_Series_Bullet, sgcCharts_Series_Sankey,
  sgcCharts_Series_Sunburst, sgcCharts_Series_Tornado, sgcCharts_VCL;

    serSunburst: TsgcChartSeries_Sunburst;

procedure TFormMain.DoLoadSunburst;
var
  i: Integer;
begin
  // one item per city; the regions and countries are the inner rings, their
  // values are the sums of their cities
  serSunburst.BeginUpdate;
  try
    for i := 0 to CS_CITY_COUNT - 1 do
      serSunburst.SetValue(CS_CITIES[i], CS_SALES[i]);
  finally
    serSunburst.EndUpdate;
  end;
  serSunburstDrill(nil);
end;

procedure TFormMain.serSunburstDrill(Sender: TObject);
begin
  // OnDrill: a click on a slice or on the centre, DrillDown, DrillUp or
  // DrillReset
  if serSunburst.DrillPath = '' then
    lblPath.Caption := 'Showing: All regions'
  else
    lblPath.Caption := 'Showing: ' + serSunburst.DrillPath;
  btnBack.Enabled := serSunburst.DrillPath <> '';
  btnReset.Enabled := serSunburst.DrillPath <> '';
end;

procedure TFormMain.btnBackClick(Sender: TObject);
begin
  serSunburst.DrillUp;
end;

procedure TFormMain.btnResetClick(Sender: TObject);
begin
  serSunburst.DrillReset;
end;

```

