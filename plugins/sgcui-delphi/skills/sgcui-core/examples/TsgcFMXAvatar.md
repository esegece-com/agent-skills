# TsgcFMXAvatar - Example

Extracted from `RT_MainFMX.pas` in the **Suite/FMX/Realtime** demo: the interface `uses` clause, the `TsgcFMXAvatar` instance declarations and the routines that use them.

API reference: [TsgcFMXAvatar](../reference/api/TsgcFMXAvatar.md)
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

    avMe: TsgcFMXAvatar;
    avUser0: TsgcFMXAvatar;
    avUser1: TsgcFMXAvatar;
    avUser2: TsgcFMXAvatar;
    avUser3: TsgcFMXAvatar;
    avUser4: TsgcFMXAvatar;
    avUser5: TsgcFMXAvatar;
    avUser6: TsgcFMXAvatar;
    avUser7: TsgcFMXAvatar;
    avUser8: TsgcFMXAvatar;
    avUser9: TsgcFMXAvatar;
    avUser10: TsgcFMXAvatar;
    avUser11: TsgcFMXAvatar;

```

