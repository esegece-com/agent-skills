# TsgcReportEngine - Example

Extracted from `frmMain.pas` in the **Reports/Delphi/MigrateFromQuickReport** demo: the interface `uses` clause, the `TsgcReportEngine` instance declarations and the routines that use them.

API reference: [TsgcReportEngine](../reference/api/TsgcReportEngine.md)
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

    sgcEngine: TsgcReportEngine;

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

procedure TformMain.SavePDF(aPDFUA: Boolean; const aFileName: string);
var
  oPages: TsgcReportPreparedPages;
  vFileName: string;
begin
  // QuickReport: QuickRep1.ExportToFilter(TQRPDFDocumentFilter.Create(...))
  vFileName := ExtractFilePath(ParamStr(0)) + aFileName;
  // PDF/UA: a tagged PDF (headings, reading order, alternate texts); Title
  // and Language are set on pdfExport in the form
  pdfExport.PDFUA := aPDFUA;
  oPages := sgcEngine.Prepare;
  try
    pdfExport.SaveToFile(oPages, vFileName);
  finally
    oPages.Free;
  end;
  lblStatus.Caption := Format('Saved %s (%d warnings)',
    [vFileName, pdfExport.Warnings.Count]);
end;

```

