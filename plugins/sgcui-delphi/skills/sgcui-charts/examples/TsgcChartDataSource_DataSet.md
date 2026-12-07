# TsgcChartDataSource_DataSet - Example

Extracted from `uChartSalesApp.pas` in the **Charts/Delphi/00.QuickStart/05.ChartSalesApp** demo: the interface `uses` clause, the `TsgcChartDataSource_DataSet` instance declarations and the routines that use them.

API reference: [TsgcChartDataSource_DataSet](../reference/api/TsgcChartDataSource_DataSet.md)
Source demo: `Charts/Delphi/00.QuickStart/05.ChartSalesApp` (file `uChartSalesApp.pas`)

```pascal
uses
  Classes, SysUtils, Controls, Forms, Dialogs, StdCtrls, ExtCtrls, Grids,
  DBGrids, DBCtrls, DB, DBClient, MidasLib,
  // sgc
  sgcUICore_Theme, sgcCharts_Chart, sgcCharts_Series, sgcCharts_DataSource,
  sgcCharts_DataSource_DataSet, sgcCharts_VCL;

    srcRevenue: TsgcChartDataSource_DataSet;
    srcCosts: TsgcChartDataSource_DataSet;

```

