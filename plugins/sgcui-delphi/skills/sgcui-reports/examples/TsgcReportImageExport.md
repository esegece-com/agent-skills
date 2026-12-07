# TsgcReportImageExport - Example

Extracted from `uReportExportPrint.pas` in the **Reports/Delphi/00.QuickStart/04.ReportExportPrint** demo: the interface `uses` clause, the `TsgcReportImageExport` instance declarations and the routines that use them.

API reference: [TsgcReportImageExport](../reference/api/TsgcReportImageExport.md)
Source demo: `Reports/Delphi/00.QuickStart/04.ReportExportPrint` (file `uReportExportPrint.pas`)

```pascal
uses
  SysUtils, Classes, Controls, Forms, StdCtrls, ExtCtrls, Dialogs, DB,
  DBClient, MidasLib,
  // sgc
  sgcReports_Model, sgcReports_Data, sgcReports_Layout, sgcReports_Engine,
  sgcReports_Export_PDF, sgcReports_Export_XLSX, sgcReports_Export_CSV,
  sgcReports_Export_Image, sgcReports_Preview_VCL;

    imageExport: TsgcReportImageExport;

procedure TfrmReportExportPrint.btnPNGClick(Sender: TObject);
begin
  // one file per page: %d is replaced by the page number
  imageExport.SaveToFiles(FPages, GetFileName('products_page%d.png'));
  lblStatus.Caption := Format('Saved %d PNG file(s), %s',
    [imageExport.PageCount(FPages), GetFileName('products_page1.png')]);
end;

```

