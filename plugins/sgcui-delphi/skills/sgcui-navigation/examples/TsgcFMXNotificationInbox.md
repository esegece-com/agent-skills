# TsgcFMXNotificationInbox - Example

Extracted from `RT_MainFMX.pas` in the **Suite/FMX/Realtime** demo: the interface `uses` clause, the `TsgcFMXNotificationInbox` instance declarations and the routines that use them.

API reference: [TsgcFMXNotificationInbox](../reference/api/TsgcFMXNotificationInbox.md)
Source demo: `Suite/FMX/Realtime` (file `RT_MainFMX.pas`)

```pascal
uses
{$IFDEF MSWINDOWS}
  Winapi.Windows,
{$ENDIF}
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.Diagnostics, System.Rtti, FMX.Types, FMX.Controls, FMX.Forms,
  FMX.Graphics, FMX.StdCtrls, FMX.Objects, FMX.Layouts, FMX.ListBox,
  FMX.TabControl, FMX.Controls.Presentation, FMX.Platform,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcUICore_Presence,
  sgcUICore_Presence_Render, sgcUICore_Presence_FMX,
  sgcNavigation_Notification, sgcNavigation_NotifyPrefs, sgcNavigation_Toast,
  sgcNavigation_Toast_FMX, sgcNavigation_Inbox, sgcNavigation_Inbox_FMX,
  sgcNavigation_NotifyPrefs_FMX, sgcToolbar_Model, sgcToolbar_FMX,
  sgcToolbar_BadgeLink, sgcDashboard_Activity, sgcDashboard_ActivityView,
  sgcDashboard_Activity_FMX, sgcGrid_Log, sgcGrid_LogLink, sgcGrid_FMX,
  RT_Sim;

    inbNotifications: TsgcFMXNotificationInbox;

procedure TFormRealtime.tbMainItemClick(Sender: TObject;
  aItem: TsgcToolbarItem);
begin
  // the bell switches the inbox between all and unread notifications
  if aItem.Index = CI_RT_BELL then
  begin
    if inbNotifications.Filter = ifiAll then
      inbNotifications.Filter := ifiUnread
    else
      inbNotifications.Filter := ifiAll;
  end;
end;

{ ... truncated, see the full demo at Suite/FMX/Realtime/RT_MainFMX.pas }
```

