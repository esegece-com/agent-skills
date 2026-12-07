# TsgcFMXMap - Example

Extracted from `frmMain.pas` in the **Dashboard/FMX/Suite** demo: the interface `uses` clause, the `TsgcFMXMap` instance declarations and the routines that use them.

API reference: [TsgcFMXMap](../reference/api/TsgcFMXMap.md)
Source demo: `Dashboard/FMX/Suite` (file `frmMain.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types,
  FMX.Controls.Presentation, FMX.ListBox, FMX.Layouts, System.SysUtils,
  System.Classes, FMX.Graphics, FMX.Controls, FMX.Forms, FMX.Dialogs,
  FMX.StdCtrls,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcDashboard_KPI,
  sgcDashboard_KPI_FMX, sgcDashboard_FMX, sgcDashboard_AI,
  sgcDashboard_AI_FMX, sgcUICore_AI_FMX, sgcGrid_FMX, sgcGrid_AI,
  sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series, sgcCharts_DataSource,
  sgcCharts_FMX, sgcMaps_Classes, sgcMaps_FMX, sgcPDF_Types,
  sgcPDF_Document, sgcPDF_Canvas, sgcPDF_ViewerFMX, sgcReports_Types,
  sgcReports_Model, sgcReports_Data, sgcReports_Fluent,
  sgcReports_Preview_FMX;

    Map: TsgcFMXMap;

procedure TFormMain.DoSetupMap;
begin
  // online OpenStreetMap tiles (the default tile source), Barcelona
  Map.CenterLatitude := 41.3874;
  Map.CenterLongitude := 2.1686;
  Map.Zoom := 12;
  Map.AddMarker(41.4036, 2.1744, 'Sagrada Familia', 'Warehouse A');
  Map.AddMarker(41.3809, 2.1228, 'Camp Nou', 'Warehouse B');
  Map.AddMarker(41.3754, 2.1780, 'Port Vell', 'Shipping dock');
end;

```

