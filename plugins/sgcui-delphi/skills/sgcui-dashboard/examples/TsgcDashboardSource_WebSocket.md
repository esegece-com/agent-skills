# TsgcDashboardSource_WebSocket - Example

Extracted from `frmMain.pas` in the **Dashboard/Delphi/LiveKPI** demo: the interface `uses` clause, the `TsgcDashboardSource_WebSocket` instance declarations and the routines that use them.

API reference: [TsgcDashboardSource_WebSocket](../reference/api/TsgcDashboardSource_WebSocket.md)
Source demo: `Dashboard/Delphi/LiveKPI` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
  // sgcWebSockets
  sgcWebSocket_Classes, sgcWebSocket,
  // sgc
  sgcUICore_Theme, sgcDashboard_KPI, sgcDashboard_KPI_VCL, sgcDashboard_VCL,
  sgcDashboardWS_Source, sgcDashboardWS_Source_WebSocket;

    srcPrice: TsgcDashboardSource_WebSocket;
    srcVolume: TsgcDashboardSource_WebSocket;
    srcSpread: TsgcDashboardSource_WebSocket;

```

