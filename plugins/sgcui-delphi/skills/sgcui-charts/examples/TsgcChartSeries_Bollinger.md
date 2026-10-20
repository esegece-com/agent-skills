# TsgcChartSeries_Bollinger - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/DrawingTools** demo: the interface `uses` clause, the `TsgcChartSeries_Bollinger` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_Bollinger](../reference/api/TsgcChartSeries_Bollinger.md)
Source demo: `Charts/Delphi/DrawingTools` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Buttons,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Buffer, sgcCharts_Axis,
  sgcCharts_Chart,
  sgcCharts_Series, sgcCharts_Series_Financial, sgcCharts_Drawing,
  sgcCharts_Interaction, sgcCharts_DataSource, sgcCharts_DataSource_CSV,
  sgcCharts_VCL;

    serBollinger: TsgcChartSeries_Bollinger;

```

