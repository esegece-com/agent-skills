# TsgcReportEngine - Example

Extracted from `uHelloReport.pas` in the **Reports/Delphi/00.QuickStart/01.HelloReport** demo: the interface `uses` clause, the `TsgcReportEngine` instance declarations and the routines that use them.

API reference: [TsgcReportEngine](../reference/api/TsgcReportEngine.md)
Source demo: `Reports/Delphi/00.QuickStart/01.HelloReport` (file `uHelloReport.pas`)

```pascal
uses
  SysUtils, Classes, Controls, Forms,
  // sgc
  sgcReports_Model, sgcReports_Engine, sgcReports_Preview_VCL;

    Engine: TsgcReportEngine;

```

