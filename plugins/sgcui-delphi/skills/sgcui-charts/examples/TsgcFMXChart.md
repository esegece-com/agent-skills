# TsgcFMXChart - Example

Extracted from `uHelloChart.pas` in the **Charts/FMX/00.QuickStart/01.HelloChart** demo: the interface `uses` clause, the `TsgcFMXChart` instance declarations and the routines that use them.

API reference: [TsgcFMXChart](../reference/api/TsgcFMXChart.md)
Source demo: `Charts/FMX/00.QuickStart/01.HelloChart` (file `uHelloChart.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Variants, FMX.Types,
  FMX.Graphics, FMX.Dialogs, FMX.StdCtrls, FMX.Controls.Presentation,
  System.Classes, FMX.Controls, FMX.Forms,
  // sgc
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_FMX;

    VCLChart: TsgcFMXChart;

```

