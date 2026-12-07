# TsgcReportPDFExport - Example

Extracted from `uReportExportPrint.pas` in the **Reports/Delphi/00.QuickStart/04.ReportExportPrint** demo: the interface `uses` clause, the `TsgcReportPDFExport` instance declarations and the routines that use them.

API reference: [TsgcReportPDFExport](../reference/api/TsgcReportPDFExport.md)
Source demo: `Reports/Delphi/00.QuickStart/04.ReportExportPrint` (file `uReportExportPrint.pas`)

```pascal
uses
  SysUtils, Classes, Controls, Forms, StdCtrls, ExtCtrls, Dialogs, DB,
  DBClient, MidasLib,
  // sgc
  sgcReports_Model, sgcReports_Data, sgcReports_Layout, sgcReports_Engine,
  sgcReports_Export_PDF, sgcReports_Export_XLSX, sgcReports_Export_CSV,
  sgcReports_Export_Image, sgcReports_Preview_VCL;

    pdfExport: TsgcReportPDFExport;

procedure TfrmReportExportPrint.btnPDFClick(Sender: TObject);
begin
  pdfExport.SaveToFile(FPages, GetFileName('products.pdf'));
  lblStatus.Caption := 'Saved ' + GetFileName('products.pdf');
end;

```

