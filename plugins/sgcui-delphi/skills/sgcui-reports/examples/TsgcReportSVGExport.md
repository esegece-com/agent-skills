# TsgcReportSVGExport - Example

Extracted from `frmMain.pas` in the **Reports/Delphi/ReportExports** demo: the interface `uses` clause, the `TsgcReportSVGExport` instance declarations and the routines that use them.

API reference: [TsgcReportSVGExport](../reference/api/TsgcReportSVGExport.md)
Source demo: `Reports/Delphi/ReportExports` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs, StdCtrls,
  ExtCtrls,
  // sgc
  sgcReports_Types, sgcReports_Model, sgcReports_Data, sgcReports_Layout,
  sgcReports_Engine, sgcReports_Export_PDF, sgcReports_Export_CSV,
  sgcReports_Export_XLSX, sgcReports_Export_Image, sgcReports_Export_ODT,
  sgcReports_Export_ODS, sgcReports_Export_RTF, sgcReports_Export_SVG,
  sgcReports_Export_Text, sgcReports_Preview_VCL;

    svgExport: TsgcReportSVGExport;

procedure TformMain.btnSVGClick(Sender: TObject);
begin
  // one SVG per page, %d is replaced by the page number
  svgExport.SaveToFiles(FPages, OutputFolder + 'orders_page%d.svg');
  Log(Format('SVG: %d pages, %sorders_page1.svg',
    [svgExport.PageCount(FPages), OutputFolder]));
end;

```

