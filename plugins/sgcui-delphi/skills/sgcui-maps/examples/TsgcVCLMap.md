# TsgcVCLMap - Example

Extracted from `frmMain.pas` in the **Dashboard/Delphi/Suite** demo: the interface `uses` clause, the `TsgcVCLMap` instance declarations and the routines that use them.

API reference: [TsgcVCLMap](../reference/api/TsgcVCLMap.md)
Source demo: `Dashboard/Delphi/Suite` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcDashboard_KPI,
  sgcDashboard_KPI_VCL, sgcDashboard_VCL, sgcDashboard_AI, sgcDashboard_AI_VCL,
  sgcUICore_AI_VCL,
  // sgcGrid
  sgcGrid_VCL, sgcGrid_AI,
  // sgcCharts
  sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series, sgcCharts_DataSource,
  sgcCharts_VCL,
  // sgcMaps
  sgcMaps_Classes, sgcMaps_VCL,
  // sgcPDF
  sgcPDF_Types, sgcPDF_Document, sgcPDF_Canvas, sgcPDF_ViewerVCL,
  // sgcReports
  sgcReports_Types, sgcReports_Model, sgcReports_Data, sgcReports_Fluent,
  sgcReports_Preview_VCL;

    Map: TsgcVCLMap;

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

