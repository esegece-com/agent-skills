# TsgcChartSeries_RangeArea - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/BusinessCharts** demo: the interface `uses` clause, the `TsgcChartSeries_RangeArea` instance declarations and the routines that use them.

API reference: [TsgcChartSeries_RangeArea](../reference/api/TsgcChartSeries_RangeArea.md)
Source demo: `Charts/Delphi/BusinessCharts` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls, Grids, DBGrids, DB, DBClient, MidasLib,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_Series_Business, sgcCharts_Annotation, sgcCharts_DataSource,
  sgcCharts_DataSource_DataSet, sgcCharts_VCL;

    serRange: TsgcChartSeries_RangeArea;

```

