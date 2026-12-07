# TsgcReportTextExport - Example

Extracted from `frmMain.pas` in the **Reports/Delphi/ReportExports** demo: the interface `uses` clause, the `TsgcReportTextExport` instance declarations and the routines that use them.

API reference: [TsgcReportTextExport](../reference/api/TsgcReportTextExport.md)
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

    textExport: TsgcReportTextExport;

procedure TformMain.btnTXTClick(Sender: TObject);
begin
  // a character grid of 6 points per column, a form feed between the pages
  textExport.SaveToFile(FPages, OutputFolder + 'orders.txt');
  Log('Text: ' + OutputFolder + 'orders.txt');
end;

```

