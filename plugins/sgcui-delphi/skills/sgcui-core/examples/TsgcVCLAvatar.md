# TsgcVCLAvatar - Example

Extracted from `RT_Main.pas` in the **Suite/Delphi/Realtime** demo: the interface `uses` clause, the `TsgcVCLAvatar` instance declarations and the routines that use them.

API reference: [TsgcVCLAvatar](../reference/api/TsgcVCLAvatar.md)
Source demo: `Suite/Delphi/Realtime` (file `RT_Main.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls, ComCtrls, Clipbrd,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcUICore_Presence,
  sgcUICore_Presence_Render, sgcUICore_Presence_VCL,
  sgcNavigation_Notification, sgcNavigation_NotifyPrefs, sgcNavigation_Toast,
  sgcNavigation_Toast_VCL, sgcNavigation_Inbox, sgcNavigation_Inbox_VCL,
  sgcNavigation_NotifyPrefs_VCL, sgcToolbar_Model, sgcToolbar_VCL,
  sgcToolbar_BadgeLink, sgcDashboard_Activity, sgcDashboard_ActivityView,
  sgcDashboard_Activity_VCL, sgcGrid_Log, sgcGrid_LogLink, sgcGrid_VCL,
  RT_Sim;

    avMe: TsgcVCLAvatar;
    avUser0: TsgcVCLAvatar;
    avUser1: TsgcVCLAvatar;
    avUser2: TsgcVCLAvatar;
    avUser3: TsgcVCLAvatar;
    avUser4: TsgcVCLAvatar;
    avUser5: TsgcVCLAvatar;
    avUser6: TsgcVCLAvatar;
    avUser7: TsgcVCLAvatar;
    avUser8: TsgcVCLAvatar;
    avUser9: TsgcVCLAvatar;
    avUser10: TsgcVCLAvatar;
    avUser11: TsgcVCLAvatar;

```

