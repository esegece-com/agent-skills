# TsgcReportHTTPEndpoint - Example

Extracted from `frmMain.pas` in the **Reports/Delphi/ReportHTTPServer** demo: the interface `uses` clause, the `TsgcReportHTTPEndpoint` instance declarations and the routines that use them.

API reference: [TsgcReportHTTPEndpoint](../reference/api/TsgcReportHTTPEndpoint.md)
Source demo: `Reports/Delphi/ReportHTTPServer` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs, StdCtrls,
  ExtCtrls, System.Net.HttpClient,
  // indy
  sgcIdContext, sgcIdCustomHTTPServer,
  // sgc
  sgcWebSocket, sgcHTML_Component, sgcHTMX_Resources,
  sgcReports_Types, sgcReports_Model, sgcReports_Data, sgcReports_Engine,
  sgcReports_Fluent, sgcReports_HTTP, sgcReports_HTML_Viewer;

    FEndpoint: TsgcReportHTTPEndpoint;

procedure TformMain.FormCreate(Sender: TObject);
begin
  BuildReport;
  BuildRegionReport;

  // the HTTP server; the endpoint hooks OnCommandGet and calls DoCommandGet
  // for every request outside /reports
  FServer := TsgcWebSocketHTTPServer.Create(nil);
  FServer.Port := CS_PORT;
  FServer.OnCommandGet := DoCommandGet;

  // the report endpoint; the report parameters arrive as param.<Name> query
  // keys (param.Regions, param.MinAmount, param.Region), checked against
  // their type before OnBeforePrepare
  FEndpoint := TsgcReportHTTPEndpoint.Create(nil);
  FEndpoint.BasePath := '/reports';
  FEndpoint.OnBeforePrepare := DoBeforePrepare;
  FEndpoint.Server := FServer;
  FEndpoint.RegisterReport('sales', FBuilder.Engine);
  // the drill through target of the report:region links
  FEndpoint.RegisterReport('region', FRegionBuilder.Engine);

  // the sgcHTML page served at /, with the interactive report viewer and
  // the parameter panel at the start side (left, right in a right to left
  // report)
  FPage := TsgcHTMLPageBuilder.Create(nil);
  FPage.Title := 'sgcReports viewer';
  FViewer := TsgcReportHTMLViewer.Create(nil);
  FViewer.Endpoint := FEndpoint;
  FViewer.ReportName := 'sales';
  FViewer.Interactive := True;
  FViewer.ParametersPosition := rvppStart;
  FViewer.PageBuilder := FPage;

  lblURL.Caption := Format('http://localhost:%d/', [CS_PORT]);

  // hidden switch used by the build verification: /test [file.txt] starts
  // the server, requests the routes, writes one PASS / FAIL line per check
  // and exits with the failure count
  if (ParamCount >= 1) and (SameText(ParamStr(1), '/test') or
    SameText(ParamStr(1), '--test') or SameText(ParamStr(1), '-test')) then
  begin
    if ParamCount >= 2 then
      FTestFile := ParamStr(2)
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'reporthttpserver_test.txt';
    Application.ShowMainForm := False;
    DoRunTest;
    Application.Terminate;
  end;
end;

procedure TformMain.FormDestroy(Sender: TObject);
begin
  if Assigned(FServer) then
    FServer.Active := False;
  FreeAndNil(FViewer);
  FreeAndNil(FPage);
  FreeAndNil(FEndpoint);
  FreeAndNil(FServer);
  FreeAndNil(FRegionBuilder);
  FreeAndNil(FBuilder);
  FreeAndNil(FRegionSales);
  FreeAndNil(FSales);
end;

```

