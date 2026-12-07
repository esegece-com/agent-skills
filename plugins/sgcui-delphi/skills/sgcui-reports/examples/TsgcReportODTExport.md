# TsgcReportODTExport - Example

Extracted from `frmMain.pas` in the **Reports/Delphi/ReportExports** demo: the interface `uses` clause, the `TsgcReportODTExport` instance declarations and the routines that use them.

API reference: [TsgcReportODTExport](../reference/api/TsgcReportODTExport.md)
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

    odtExport: TsgcReportODTExport;

procedure TformMain.btnODTClick(Sender: TObject);
begin
  // omFixed (the default) keeps every object at its page position, omFlow
  // writes the report as one editable table
  odtExport.Mode := omFixed;
  odtExport.SaveToFile(FPages, OutputFolder + 'orders.odt');
  Log('ODT: ' + OutputFolder + 'orders.odt');
end;

```

