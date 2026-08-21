# TsgcWSPServer_RTCPeerConnection - Example

Extracted from `FRTC_WebSocketServer.pas` in the **35.P2P/05.RTCPeerConnection** demo: the interface `uses` clause, the `TsgcWSPServer_RTCPeerConnection` instance declarations and the routines that use them.

API reference: [TsgcWSPServer_RTCPeerConnection](../reference/api/TsgcWSPServer_RTCPeerConnection.md)
Source demo: `35.P2P/05.RTCPeerConnection` (file `FRTC_WebSocketServer.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, DB, Grids, DBGrids, DBClient, Math, Activex,
  StrUtils,
  // sgc
  sgcWebSocket_Server, sgcWebSocket,  sgcWebSocket_Classes, sgcBase_Classes,
  sgcTCP_Classes, sgcWebSocket_Classes_Indy, sgcSocket_Classes,
  sgcWebSocket_Types, sgcWebSocket_Protocol_Base_Server,
  sgcWebSocket_Protocol_RTCPeerConnection_Server, sgcWebSocket_Protocols;

    sgcWSPServer_RTCPeerConnection1: TsgcWSPServer_RTCPeerConnection;

procedure TfrmServer.sgcWSPServer_RTCPeerConnection1Connect(Connection:
    TsgcWSConnection);
begin
  memoLog.Lines.Add('Connected: ' + Connection.Guid);
end;

procedure TfrmServer.sgcWSPServer_RTCPeerConnection1Disconnect(Connection:
    TsgcWSConnection; Code: Integer);
begin
  memoLog.Lines.Add('Disconnected (' + IntToStr(Code) + '): ' + Connection.Guid);
end;

procedure TfrmServer.sgcWSPServer_RTCPeerConnection1Error(Connection:
    TsgcWSConnection; const Error: string);
begin
  memoLog.Lines.Add('Error: ' + Connection.Guid + ':' + Error);
end;

```

