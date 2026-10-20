# TsgcChartSeries_FastLine - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/FMXMobile** demo: the interface `uses` clause, the `TsgcChartSeries_FastLine` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_FastLine](../reference/api/TsgcChartSeries_FastLine.md)
Source demo: `Charts/Delphi/FMXMobile` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.SyncObjs, System.Math, FMX.Types, FMX.Controls, FMX.Forms,
  FMX.StdCtrls, FMX.TabControl, FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_DataSource,
  sgcCharts_FMX;

    serLive: TsgcChartSeries_FastLine;

```

