# TsgcChartDataSource_SSE - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/SSEFeed** demo: the interface `uses` clause, the `TsgcChartDataSource_SSE` instance declarations and the routines that use them.

API reference: [TsgcChartDataSource_SSE](../reference/api/TsgcChartDataSource_SSE.md)
Source demo: `Charts/Delphi/SSEFeed` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  IdContext, IdTCPServer, IdSocketHandle,
  // sgcWebSockets
  sgcHTTP, sgcHTTP_Client,
  // sgcCharts
  sgcCharts_Types, sgcCharts_Axis, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_VCL, sgcCharts_DataSource, sgcChartsWS_DataSource_SSE;

    dsSSE: TsgcChartDataSource_SSE;

procedure TFormMain.DoStart;
var
  vPort: Integer;
begin
  DoStop;
  vPort := StrToIntDef(edPort.Text, 5416);
  // ... the event stream server listens on the loopback interface only
  FServer.Bindings.Clear;
  with FServer.Bindings.Add do
  begin
    IP := '127.0.0.1';
    Port := vPort;
  end;
  FStopping := False;
  FServer.Active := True;
  serValue.Clear;
  dsSSE.ResetStream;
  FThread := TSSEThread.Create(Self, 'http://127.0.0.1:' + IntToStr(vPort) +
    '/stream');
  DoStatus('Streaming http://127.0.0.1:' + IntToStr(vPort) + '/stream');
end;

```

