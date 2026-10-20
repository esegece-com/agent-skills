# TsgcReportCSVExport - Example

Extracted from `frmMain.pas` in the **Reports/Delphi/ReportExports** demo: the interface `uses` clause, the `TsgcReportCSVExport` instance declarations and the routines that use them.

API reference: [TsgcReportCSVExport](../reference/api/TsgcReportCSVExport.md)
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

    csvExport: TsgcReportCSVExport;

procedure TformMain.btnCSVClick(Sender: TObject);
begin
  csvExport.SaveToFile(FPages, OutputFolder + 'orders.csv');
  Log('CSV: ' + OutputFolder + 'orders.csv');
end;

```

