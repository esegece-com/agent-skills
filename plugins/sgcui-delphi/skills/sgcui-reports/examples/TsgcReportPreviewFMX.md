# TsgcReportPreviewFMX - Example

Extracted from `frmMain.pas` in the **Dashboard/FMX/Suite** demo: the interface `uses` clause, the `TsgcReportPreviewFMX` instance declarations and the routines that use them.

API reference: [TsgcReportPreviewFMX](../reference/api/TsgcReportPreviewFMX.md)
Source demo: `Dashboard/FMX/Suite` (file `frmMain.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types,
  FMX.Controls.Presentation, FMX.ListBox, FMX.Layouts, System.SysUtils,
  System.Classes, FMX.Graphics, FMX.Controls, FMX.Forms, FMX.Dialogs,
  FMX.StdCtrls,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcDashboard_KPI,
  sgcDashboard_KPI_FMX, sgcDashboard_FMX, sgcDashboard_AI,
  sgcDashboard_AI_FMX, sgcUICore_AI_FMX, sgcGrid_FMX, sgcGrid_AI,
  sgcCharts_Types, sgcCharts_Chart, sgcCharts_Series, sgcCharts_DataSource,
  sgcCharts_FMX, sgcMaps_Classes, sgcMaps_FMX, sgcPDF_Types,
  sgcPDF_Document, sgcPDF_Canvas, sgcPDF_ViewerFMX, sgcReports_Types,
  sgcReports_Model, sgcReports_Data, sgcReports_Fluent,
  sgcReports_Preview_FMX;

    FPreview: TsgcReportPreviewFMX;

procedure TFormMain.FormDestroy(Sender: TObject);
begin
  tmrFeed.Enabled := False;
  if Assigned(FPreview) then
    FPreview.Engine := nil;
  FreeAndNil(FBuilder);
end;

procedure TFormMain.DoCreateReport;
begin
  // a tiny report built in code with sgcReports, rows from inline JSON
  FSales := TsgcReportJSONSource.Create(Self);
  FSales.SourceName := 'Sales';
  FSales.JSON := '[{"Product":"Sensors","Amount":1250.5},' +
    '{"Product":"Gateways","Amount":980},' +
    '{"Product":"Licences","Amount":2310.75},' +
    '{"Product":"Support","Amount":640}]';
  FBuilder := TsgcReportBuilder.Create;
  FBuilder.Title('Sales').Author('eSeGeCe').Units(ruMillimeters).Style('Base')
    .Font('Arial', 10).EndStyle.Style('Title').Font('Arial', 16)
    .Bold.EndStyle.Page.Paper(rpsA4).Margins(15).ReportTitle(12).Style('Title')
    .Text('Sales by product', 0, 0, 180, 10).EndBand.MasterData('Sales', 7)
    .Style('Base').Text('[Sales.Product]', 2, 0, 100, 6).Text('[Sales.Amount]',
    110, 0, 70, 6).AlignRight.Format('#,0.00').EndBand.Summary(12).Style('Base')
    .Line(0, 2, 180, 2)
    .Text('Total [FormatFloat(''#,0.00'', Sum(Sales.Amount))]', 80, 4, 100, 7)
    .AlignRight.Bold.EndBand.EndPage.Data(FSales);
  FPreview := TsgcReportPreviewFMX.Create(Self);
  FPreview.Parent := tileReport;
  FPreview.Align := TAlignLayout.Client;
  FPreview.Engine := FBuilder.Engine;
  FBuilder.Flush;
  FPreview.Prepare;
end;

```

