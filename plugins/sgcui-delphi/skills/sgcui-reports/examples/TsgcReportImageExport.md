# TsgcReportImageExport - Example

Extracted from `frmMain.pas` in the **Reports/Delphi/ReportExports** demo: the interface `uses` clause, the `TsgcReportImageExport` instance declarations and the routines that use them.

API reference: [TsgcReportImageExport](../reference/api/TsgcReportImageExport.md)
Source demo: `Reports/Delphi/ReportExports` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs, StdCtrls,
  ExtCtrls,
  // sgc
  sgcReports_Types, sgcReports_Model, sgcReports_Data, sgcReports_Layout,
  sgcReports_Engine, sgcReports_Export_PDF, sgcReports_Export_CSV,
  sgcReports_Export_XLSX, sgcReports_Export_Image, sgcReports_Preview_VCL;

    imageExport: TsgcReportImageExport;

procedure TformMain.btnPNGClick(Sender: TObject);
begin
  // one PNG per page, %d is replaced by the page number
  imageExport.SaveToFiles(FPages, OutputFolder + 'orders_page%d.png');
  Log(Format('PNG: %d pages, %sorders_page1.png',
    [imageExport.PageCount(FPages), OutputFolder]));
end;

```

