# TsgcVCLNavigationBreadcrumb - Example

Extracted from `uNavMailDesk.pas` in the **Navigation/Delphi/00.QuickStart/05.NavMailDesk** demo: the interface `uses` clause, the `TsgcVCLNavigationBreadcrumb` instance declarations and the routines that use them.

API reference: [TsgcVCLNavigationBreadcrumb](../reference/api/TsgcVCLNavigationBreadcrumb.md)
Source demo: `Navigation/Delphi/00.QuickStart/05.NavMailDesk` (file `uNavMailDesk.pas`)

```pascal
uses
  SysUtils, Classes, Graphics, Controls, Forms, StdCtrls, ExtCtrls, ComCtrls,
  // sgc
  sgcNavigation_Model, sgcNavigation_VCL, sgcNavigation_Tabs,
  sgcNavigation_Tabs_VCL, sgcNavigation_Notification, sgcNavigation_Toast_VCL;

    Crumb: TsgcVCLNavigationBreadcrumb;

```

