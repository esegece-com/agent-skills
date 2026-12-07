# TsgcReportDataSetSource - Example

Extracted from `uReportDataList.pas` in the **Reports/Delphi/00.QuickStart/02.ReportDataList** demo: the interface `uses` clause, the `TsgcReportDataSetSource` instance declarations and the routines that use them.

API reference: [TsgcReportDataSetSource](../reference/api/TsgcReportDataSetSource.md)
Source demo: `Reports/Delphi/00.QuickStart/02.ReportDataList` (file `uReportDataList.pas`)

```pascal
uses
  SysUtils, Classes, Controls, Forms, DB, DBClient, MidasLib,
  // sgc
  sgcReports_Model, sgcReports_Data, sgcReports_Engine,
  sgcReports_Preview_VCL;

    srcProducts: TsgcReportDataSetSource;

procedure TfrmReportDataList.FormCreate(Sender: TObject);
begin
  DoLoadProducts;
  // the report finds the data by the SourceName of every source added here
  Engine.AddDataSource(srcProducts);
  Preview.Prepare;
  Preview.FitWidth;
end;

```

