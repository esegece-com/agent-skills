# TsgcGridFeedSource_WebSocket - Example

Extracted from `frmMain.pas` in the **Grid/Delphi/LiveFeed** demo: the interface `uses` clause, the `TsgcGridFeedSource_WebSocket` instance declarations and the routines that use them.

API reference: [TsgcGridFeedSource_WebSocket](../reference/api/TsgcGridFeedSource_WebSocket.md)
Source demo: `Grid/Delphi/LiveFeed` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgcWebSockets
  sgcWebSocket_Classes, sgcWebSocket,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcGrid_Columns, sgcGrid_Data,
  sgcGrid_VCL, sgcGridWS_Source, sgcGridWS_Source_WebSocket;

    FeedSource: TsgcGridFeedSource_WebSocket;

```

