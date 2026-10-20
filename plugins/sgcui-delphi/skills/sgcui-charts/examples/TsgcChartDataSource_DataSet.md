# TsgcChartDataSource_DataSet - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/BusinessCharts** demo: the interface `uses` clause, the `TsgcChartDataSource_DataSet` instance declarations and the routines that use them.

API reference: [TsgcChartDataSource_DataSet](../reference/api/TsgcChartDataSource_DataSet.md)
Source demo: `Charts/Delphi/BusinessCharts` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls, Grids, DBGrids, DB, DBClient, MidasLib,
  // sgc
  sgcUICore_Theme, sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_Series_Business, sgcCharts_Annotation, sgcCharts_DataSource,
  sgcCharts_DataSource_DataSet, sgcCharts_VCL;

    srcRange: TsgcChartDataSource_DataSet;
    srcValue: TsgcChartDataSource_DataSet;
    srcUnits: TsgcChartDataSource_DataSet;

```

