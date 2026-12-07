# TsgcVCLPresenceIndicator - Example

Extracted from `RT_Main.pas` in the **Suite/Delphi/Realtime** demo: the interface `uses` clause, the `TsgcVCLPresenceIndicator` instance declarations and the routines that use them.

API reference: [TsgcVCLPresenceIndicator](../reference/api/TsgcVCLPresenceIndicator.md)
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

    piUser0: TsgcVCLPresenceIndicator;
    piUser1: TsgcVCLPresenceIndicator;
    piUser2: TsgcVCLPresenceIndicator;
    piUser3: TsgcVCLPresenceIndicator;
    piUser4: TsgcVCLPresenceIndicator;
    piUser5: TsgcVCLPresenceIndicator;
    piUser6: TsgcVCLPresenceIndicator;
    piUser7: TsgcVCLPresenceIndicator;
    piUser8: TsgcVCLPresenceIndicator;
    piUser9: TsgcVCLPresenceIndicator;
    piUser10: TsgcVCLPresenceIndicator;
    piUser11: TsgcVCLPresenceIndicator;

```

