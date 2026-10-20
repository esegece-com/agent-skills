# TsgcReportHTTPEndpoint - Example

Extracted from `frmMain.pas` in the **Reports/Delphi/ReportHTTPServer** demo: the interface `uses` clause, the `TsgcReportHTTPEndpoint` instance declarations and the routines that use them.

API reference: [TsgcReportHTTPEndpoint](../reference/api/TsgcReportHTTPEndpoint.md)
Source demo: `Reports/Delphi/ReportHTTPServer` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs, StdCtrls,
  ExtCtrls,
  // indy
  sgcIdContext, sgcIdCustomHTTPServer,
  // sgc
  sgcWebSocket, sgcHTML_Component,
  sgcReports_Types, sgcReports_Data, sgcReports_Engine, sgcReports_Fluent,
  sgcReports_HTTP, sgcReports_HTML_Viewer;

    FEndpoint: TsgcReportHTTPEndpoint;

procedure TformMain.FormCreate(Sender: TObject);
begin
  BuildReport;

  // the HTTP server; the endpoint hooks OnCommandGet and calls DoCommandGet
  // for every request outside /reports
  FServer := TsgcWebSocketHTTPServer.Create(nil);
  FServer.Port := CS_PORT;
  FServer.OnCommandGet := DoCommandGet;

  // the report endpoint; only query parameters that exist in the engine
  // Variables (here Region) reach the report
  FEndpoint := TsgcReportHTTPEndpoint.Create(nil);
  FEndpoint.BasePath := '/reports';
  FEndpoint.OnBeforePrepare := DoBeforePrepare;
  FEndpoint.Server := FServer;
  FEndpoint.RegisterReport('sales', FBuilder.Engine);

  // the sgcHTML page served at /, with the report viewer
  FPage := TsgcHTMLPageBuilder.Create(nil);
  FPage.Title := 'sgcReports viewer';
  FViewer := TsgcReportHTMLViewer.Create(nil);
  FViewer.Endpoint := FEndpoint;
  FViewer.ReportName := 'sales';
  FViewer.PageBuilder := FPage;

  lblURL.Caption := Format('http://localhost:%d/', [CS_PORT]);
end;

procedure TformMain.FormDestroy(Sender: TObject);
begin
  if Assigned(FServer) then
    FServer.Active := False;
  FreeAndNil(FViewer);
  FreeAndNil(FPage);
  FreeAndNil(FEndpoint);
  FreeAndNil(FServer);
  FreeAndNil(FBuilder);
  FreeAndNil(FSales);
end;

```

