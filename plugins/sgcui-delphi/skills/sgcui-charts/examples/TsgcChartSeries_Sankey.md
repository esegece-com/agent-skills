# TsgcChartSeries_Sankey - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/BulletSankeySunburstTornado** demo: the interface `uses` clause, the `TsgcChartSeries_Sankey` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Sankey](../reference/api/TsgcChartSeries_Sankey.md)
Source demo: `Charts/Delphi/BulletSankeySunburstTornado` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_Series_Category, sgcCharts_Series_Bullet, sgcCharts_Series_Sankey,
  sgcCharts_Series_Sunburst, sgcCharts_Series_Tornado, sgcCharts_VCL;

    serSankey: TsgcChartSeries_Sankey;

procedure TFormMain.DoLoadSankey;
begin
  // an energy balance in TWh: primary sources, conversion, final use; the
  // nodes are added by AddLink, their order of appearance sets the columns
  serSankey.BeginUpdate;
  try
    serSankey.AddLink('Coal', 'Electricity', 38);
    serSankey.AddLink('Natural gas', 'Electricity', 52);
    serSankey.AddLink('Natural gas', 'Heat', 34);
    serSankey.AddLink('Nuclear', 'Electricity', 48);
    serSankey.AddLink('Wind', 'Electricity', 41);
    serSankey.AddLink('Solar', 'Electricity', 26);
    serSankey.AddLink('Hydro', 'Electricity', 17);
    serSankey.AddLink('Biomass', 'Heat', 14);
    serSankey.AddLink('Electricity', 'Homes', 64);
    serSankey.AddLink('Electricity', 'Industry', 72);
    serSankey.AddLink('Electricity', 'Transport', 18);
    serSankey.AddLink('Electricity', 'Losses', 68);
    serSankey.AddLink('Heat', 'Homes', 26);
    serSankey.AddLink('Heat', 'Industry', 15);
    serSankey.AddLink('Heat', 'Losses', 7);
  finally
    serSankey.EndUpdate;
  end;
end;

procedure TFormMain.cbLinkColorsChange(Sender: TObject);
begin
  // the combo items follow TsgcChartSankeyLinkColorMode
  serSankey.LinkColorMode := TsgcChartSankeyLinkColorMode
    (cbLinkColors.ItemIndex);
end;

```

