# TsgcFMXActivityFeed - Example

Extracted from `RT_MainFMX.pas` in the **Suite/FMX/Realtime** demo: the interface `uses` clause, the `TsgcFMXActivityFeed` instance declarations and the routines that use them.

API reference: [TsgcFMXActivityFeed](../reference/api/TsgcFMXActivityFeed.md)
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

    actFeed: TsgcFMXActivityFeed;

procedure TFormRealtime.avTeamUserClick(Sender: TObject;
  aUser: TsgcUIPresenceCustomUser);
begin
  // a click on a team member filters the activity feed by that actor
  if actFeed.FilterActorId = aUser.Id then
    actFeed.FilterActorId := ''
  else
    actFeed.FilterActorId := aUser.Id;
  tcActivity.ActiveTab := tsFeed;
end;

{ ... truncated, see the full demo at Suite/FMX/Realtime/RT_MainFMX.pas }
```

