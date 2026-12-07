# TsgcChartSeries_Bullet - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/BulletSankeySunburstTornado** demo: the interface `uses` clause, the `TsgcChartSeries_Bullet` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Bullet](../reference/api/TsgcChartSeries_Bullet.md)
Source demo: `Charts/Delphi/BulletSankeySunburstTornado` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_Series_Category, sgcCharts_Series_Bullet, sgcCharts_Series_Sankey,
  sgcCharts_Series_Sunburst, sgcCharts_Series_Tornado, sgcCharts_VCL;

    serBullet: TsgcChartSeries_Bullet;

procedure TFormMain.DoLoadBullet;
var
  vIndex: Integer;
begin
  // four KPI rows; every row has its own scale, its qualitative bands (the
  // band limits) and a target marker
  serBullet.BeginUpdate;
  try
    vIndex := serBullet.AddItem('Revenue (k$)', 270, 250, '150,225,300');
    serBullet.Items[vIndex].Max := 300;
    vIndex := serBullet.AddItem('Profit margin (%)', 22.5, 26, '15,20,25');
    serBullet.Items[vIndex].Max := 30;
    vIndex := serBullet.AddItem('New customers', 1680, 1500, [1000, 1400]);
    serBullet.Items[vIndex].Max := 2000;
    vIndex := serBullet.AddItem('Satisfaction (1-5)', 4.2, 4.5, [3.5, 4.25]);
    serBullet.Items[vIndex].Min := 0;
    serBullet.Items[vIndex].Max := 5;
  finally
    serBullet.EndUpdate;
  end;
end;

procedure TFormMain.chkVerticalClick(Sender: TObject);
begin
  if chkVertical.Checked then
    serBullet.Orientation := cboVertical
  else
    serBullet.Orientation := cboHorizontal;
end;

```

