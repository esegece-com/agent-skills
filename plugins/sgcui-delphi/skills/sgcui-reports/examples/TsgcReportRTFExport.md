# TsgcReportRTFExport - Example

Extracted from `frmMain.pas` in the **Reports/Delphi/ReportExports** demo: the interface `uses` clause, the `TsgcReportRTFExport` instance declarations and the routines that use them.

API reference: [TsgcReportRTFExport](../reference/api/TsgcReportRTFExport.md)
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

    rtfExport: TsgcReportRTFExport;

procedure TformMain.btnRTFClick(Sender: TObject);
begin
  // every object in a positioned frame, one section per page size
  rtfExport.SaveToFile(FPages, OutputFolder + 'orders.rtf');
  Log('RTF: ' + OutputFolder + 'orders.rtf');
end;

```

