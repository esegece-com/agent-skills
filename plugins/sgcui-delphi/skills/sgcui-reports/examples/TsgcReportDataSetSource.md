# TsgcReportDataSetSource - Example

Extracted from `frmMain.pas` in the **Reports/Delphi/MigrateFromQuickReport** demo: the interface `uses` clause, the `TsgcReportDataSetSource` instance declarations and the routines that use them.

API reference: [TsgcReportDataSetSource](../reference/api/TsgcReportDataSetSource.md)
Source demo: `Reports/Delphi/MigrateFromQuickReport` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs, StdCtrls,
  ExtCtrls, DB, DBClient, MidasLib,
  // sgc
  sgcReports_Types, sgcReports_Model, sgcReports_Data, sgcReports_Layout,
  sgcReports_Engine,
  sgcReports_Export_PDF, sgcReports_Preview_VCL;

    srcInvoices: TsgcReportDataSetSource;
    srcLines: TsgcReportDataSetSource;

procedure TformMain.FormCreate(Sender: TObject);
begin
  CreateData;
  CreateLayout;
  // QuickReport: TQuickRep.DataSet and TQRSubDetail.DataSet. sgcReports: the
  // sources are registered in the engine and referenced by name in the bands
  sgcEngine.AddDataSource(srcInvoices);
  sgcEngine.AddDataSource(srcLines);
  btnPreviewClick(nil);
end;

```

