# TsgcReportCSVExport - Example

Extracted from `uReportExportPrint.pas` in the **Reports/Delphi/00.QuickStart/04.ReportExportPrint** demo: the interface `uses` clause, the `TsgcReportCSVExport` instance declarations and the routines that use them.

API reference: [TsgcReportCSVExport](../reference/api/TsgcReportCSVExport.md)
Source demo: `Reports/Delphi/00.QuickStart/04.ReportExportPrint` (file `uReportExportPrint.pas`)

```pascal
uses
  SysUtils, Classes, Controls, Forms, StdCtrls, ExtCtrls, Dialogs, DB,
  DBClient, MidasLib,
  // sgc
  sgcReports_Model, sgcReports_Data, sgcReports_Layout, sgcReports_Engine,
  sgcReports_Export_PDF, sgcReports_Export_XLSX, sgcReports_Export_CSV,
  sgcReports_Export_Image, sgcReports_Preview_VCL;

    csvExport: TsgcReportCSVExport;

procedure TfrmReportExportPrint.btnCSVClick(Sender: TObject);
begin
  csvExport.SaveToFile(FPages, GetFileName('products.csv'));
  lblStatus.Caption := 'Saved ' + GetFileName('products.csv');
end;

```

