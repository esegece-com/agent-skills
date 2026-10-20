# TsgcFMXReportDesigner - Example

Extracted from `frmMain.pas` in the **Reports/Delphi/ReportDesignerFMX** demo: the interface `uses` clause, the `TsgcFMXReportDesigner` instance declarations and the routines that use them.

API reference: [TsgcFMXReportDesigner](../reference/api/TsgcFMXReportDesigner.md)
Source demo: `Reports/Delphi/ReportDesignerFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.IOUtils, FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics,
  FMX.StdCtrls, FMX.Layouts, FMX.Dialogs, FMX.Controls.Presentation,
  // sgc
  sgcReports_Types, sgcReports_Model, sgcReports_Data, sgcReports_Layout,
  sgcReports_Engine, sgcReports_Definition, sgcReports_Export_PDF,
  sgcReports_Export_DOCX, sgcReports_Export_HTML, sgcReports_Expressions,
  sgcReportDesign_Palette, sgcReports_Designer_FMX, sgcUICore_Lang,
  sgcReportDesign_Strings;

    FDesigner: TsgcFMXReportDesigner;

procedure TformMain.FormCreate(Sender: TObject);
begin
  FReport := TsgcReport.Create(Self);
  FEngine := TsgcReportEngine.Create(Self);
  FEngine.Report := FReport;
  FLines := TsgcReportJSONSource.Create(Self);
  FLines.SourceName := 'Lines';
  FSales := TsgcReportJSONSource.Create(Self);
  FSales.SourceName := 'Sales';
  CreateData;
  FPDF := TsgcReportPDFExport.Create(Self);
  FDOCX := TsgcReportDOCXExport.Create(Self);
  FHTML := TsgcReportHTMLExport.Create(Self);

  // the designer edits FEngine.Report; its data sources fill the data tree
  // and the inspector choices and are registered with the engine
  FDesigner := TsgcFMXReportDesigner.Create(Self);
  FDesigner.Parent := lytDesigner;
  FDesigner.Align := TAlignLayout.Client;
  FDesigner.Engine := FEngine;
  FDesigner.AddDataSource(FLines);
  FDesigner.AddDataSource(FSales);
  LoadSample;

  // hidden switch used by the build verification: /test [file.txt] runs the
  // self test, writes one PASS / FAIL line per check and exits with the
  // failure count
  if (ParamCount >= 1) and (SameText(ParamStr(1), '/test') or
    SameText(ParamStr(1), '--test') or SameText(ParamStr(1), '-test')) then
  begin
    if ParamCount >= 2 then
      FTestFile := ParamStr(2)
    else
      FTestFile := OutputFolder + 'reportdesignerfmx_test.txt';
    tmrTest.Enabled := True;
  end;
end;

procedure TformMain.FormDestroy(Sender: TObject);
begin
  // the designer goes before the engine and the report it edits
  FreeAndNil(FDesigner);
end;

procedure TformMain.LoadSample;
var
  oReport: TsgcReport;
  vFile: string;
begin
  // the sample is built in code, saved as a JSON definition and loaded in
  // the designer like any report file
  vFile := OutputFolder + 'invoice_sample.json';
  oReport := TsgcReport.Create(nil);
  try
    BuildSample(oReport);
    sgcReportSaveToJSONFile(oReport, vFile);
  finally
    oReport.Free;
  end;
  FDesigner.LoadFromFile(vFile);
  Log('Sample invoice loaded from ' + vFile);
end;

procedure TformMain.btnNewClick(Sender: TObject);
begin
  FDesigner.NewReport;
  Log('New report');
end;

procedure TformMain.btnOpenClick(Sender: TObject);
var
  oDialog: TOpenDialog;
begin
  oDialog := TOpenDialog.Create(nil);
  try
    oDialog.Filter := sgcUIText(@S_SGC_RDV_FILTER_JSON);
    oDialog.InitialDir := OutputFolder;
    if oDialog.Execute then
    begin
      FDesigner.LoadFromFile(oDialog.FileName);
      Log('Opened ' + oDialog.FileName);
    end;
  finally
    oDialog.Free;
  end;
end;

procedure TformMain.btnSaveClick(Sender: TObject);
var
  oDialog: TSaveDialog;
begin
  oDialog := TSaveDialog.Create(nil);
  try
    oDialog.Filter := sgcUIText(@S_SGC_RDV_FILTER_JSON);
    oDialog.DefaultExt := 'json';
    oDialog.InitialDir := OutputFolder;
    oDialog.FileName := 'invoice.json';
    if oDialog.Execute then
    begin
      FDesigner.SaveToFile(oDialog.FileName);
      Log('Saved ' + oDialog.FileName);
    end;
  finally
    oDialog.Free;
  end;
end;

procedure TformMain.btnPreviewClick(Sender: TObject);
begin
  if FDesigner.PreviewActive then
  begin
    FDesigner.ShowDesign;
    btnPreview.Text := 'Preview';
  end
  else
  begin
    FDesigner.ShowPreview;
    btnPreview.Text := 'Design';
  end;
end;

{ ... truncated, see the full demo at Reports/Delphi/ReportDesignerFMX/frmMain.pas }
```

