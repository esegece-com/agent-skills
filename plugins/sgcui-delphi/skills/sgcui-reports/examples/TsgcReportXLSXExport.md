# TsgcReportXLSXExport - Example

Extracted from `frmMain.pas` in the **Reports/Delphi/ReportDatabaseSQL** demo: the interface `uses` clause, the `TsgcReportXLSXExport` instance declarations and the routines that use them.

API reference: [TsgcReportXLSXExport](../reference/api/TsgcReportXLSXExport.md)
Source demo: `Reports/Delphi/ReportDatabaseSQL` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Variants,
  Graphics, Controls, Forms, Dialogs, StdCtrls, ExtCtrls, ComCtrls, DB,
  FireDAC.Stan.Intf, FireDAC.Stan.Option, FireDAC.Stan.Error,
  FireDAC.Stan.Param, FireDAC.Stan.Def, FireDAC.Stan.Pool, FireDAC.Stan.Async,
  FireDAC.Stan.ExprFuncs, FireDAC.UI.Intf, FireDAC.VCLUI.Wait,
  FireDAC.Phys.Intf, FireDAC.Phys, FireDAC.Phys.SQLite, FireDAC.Phys.SQLiteDef,
  FireDAC.Phys.SQLiteWrapper.Stat, FireDAC.DatS, FireDAC.DApt.Intf,
  FireDAC.DApt, FireDAC.Comp.Client, FireDAC.Comp.DataSet,
  // sgc
  sgcReports_Types, sgcReports_Model, sgcReports_Data, sgcReports_Layout,
  sgcReports_Engine, sgcReports_JSON, sgcReports_Definition,
  sgcReports_Export_PDF, sgcReports_Export_XLSX, sgcReports_Preview_VCL;

    xlsxExport: TsgcReportXLSXExport;

procedure TformMain.ExportXLSX(const aFileName: string);
begin
  if not Assigned(FPages) then
    RunReport;
  xlsxExport.SaveToFile(FPages, aFileName);
end;

```

