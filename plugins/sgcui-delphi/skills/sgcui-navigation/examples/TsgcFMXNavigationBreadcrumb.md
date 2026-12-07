# TsgcFMXNavigationBreadcrumb - Example

Extracted from `uNavMailDesk.pas` in the **Navigation/FMX/00.QuickStart/05.NavMailDesk** demo: the interface `uses` clause, the `TsgcFMXNavigationBreadcrumb` instance declarations and the routines that use them.

API reference: [TsgcFMXNavigationBreadcrumb](../reference/api/TsgcFMXNavigationBreadcrumb.md)
Source demo: `Navigation/FMX/00.QuickStart/05.NavMailDesk` (file `uNavMailDesk.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Dialogs,
  FMX.Controls.Presentation, FMX.Grid, FMX.Grid.Style, System.Rtti, FMX.Objects,
  FMX.Memo, FMX.ScrollBox, FMX.Memo.Types, System.SysUtils, System.Classes,
  FMX.Graphics, FMX.Controls, FMX.Forms, FMX.StdCtrls,
  // sgc
  sgcNavigation_Model, sgcNavigation_FMX, sgcNavigation_Tabs,
  sgcNavigation_Tabs_FMX, sgcNavigation_Notification,
  sgcNavigation_Toast_FMX;

    Crumb: TsgcFMXNavigationBreadcrumb;

```

