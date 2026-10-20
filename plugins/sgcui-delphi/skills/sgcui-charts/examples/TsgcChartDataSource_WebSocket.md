# TsgcChartDataSource_WebSocket - Example

Extracted from `frmMain.pas` in the **Charts/Delphi/WebSocketFeed** demo: the interface `uses` clause, the `TsgcChartDataSource_WebSocket` instance declarations and the routines that use them.

API reference: [TsgcChartDataSource_WebSocket](../reference/api/TsgcChartDataSource_WebSocket.md)
Source demo: `Charts/Delphi/WebSocketFeed` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
  Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgcWebSockets
  sgcWebSocket_Classes, sgcWebSocket, sgcWebSocket_Types,
  // sgcCharts
  sgcCharts_Types, sgcCharts_Axis, sgcCharts_Chart, sgcCharts_Series,
  sgcCharts_VCL, sgcCharts_DataSource, sgcChartsWS_DataSource_WebSocket;

    dsWebSocket: TsgcChartDataSource_WebSocket;

```

