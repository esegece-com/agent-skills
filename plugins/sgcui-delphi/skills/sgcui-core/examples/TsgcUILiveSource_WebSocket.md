# TsgcUILiveSource_WebSocket - Example

Extracted from `RTL_Main.pas` in the **Suite/Delphi/RealtimeLive** demo: the interface `uses` clause, the `TsgcUILiveSource_WebSocket` instance declarations and the routines that use them.

API reference: [TsgcUILiveSource_WebSocket](../reference/api/TsgcUILiveSource_WebSocket.md)
Source demo: `Suite/Delphi/RealtimeLive` (file `RTL_Main.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls, ComCtrls, Clipbrd, WinSock,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcUICore_Presence,
  sgcUICore_Presence_Render, sgcUICore_Presence_VCL,
  sgcNavigation_Notification, sgcNavigation_NotifyPrefs, sgcNavigation_Toast,
  sgcNavigation_Toast_VCL, sgcNavigation_Inbox, sgcNavigation_Inbox_VCL,
  sgcNavigation_NotifyPrefs_VCL, sgcToolbar_Model, sgcToolbar_VCL,
  sgcToolbar_BadgeLink, sgcDashboard_Activity, sgcDashboard_ActivityView,
  sgcDashboard_Activity_VCL, sgcGrid_Log, sgcGrid_LogLink, sgcGrid_VCL,
  sgcWebSocket_Classes, sgcWebSocket, sgcUICoreWS_Live,
  sgcUICoreWS_Live_WebSocket, RT_Sim;

    srcLive: TsgcUILiveSource_WebSocket;

procedure TFormRealtimeLive.srcLiveMessage(Sender: TObject; const aText: string;
  aApplied: Integer);
begin
  // after the bindings ran: aApplied is the number of models that took the
  // message, 0 leaves it to the application
  Inc(FLiveMessages);
  Inc(FLiveApplied, aApplied);
  if aApplied = 0 then
    Inc(FLiveUnapplied);
  DoShowStatus;
end;

procedure TFormRealtimeLive.srcLiveError(Sender: TObject; const aError: string);
begin
  Inc(FLiveErrors);
  FLastError := aError;
end;

```

