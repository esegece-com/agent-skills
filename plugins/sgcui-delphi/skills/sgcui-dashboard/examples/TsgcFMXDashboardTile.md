# TsgcFMXDashboardTile - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/SidebarFMX** demo: the interface `uses` clause, the `TsgcFMXDashboardTile` instance declarations and the routines that use them.

API reference: [TsgcFMXDashboardTile](../reference/api/TsgcFMXDashboardTile.md)
Source demo: `Navigation/Delphi/SidebarFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.Dialogs,
  FMX.StdCtrls, FMX.Objects, FMX.Layouts, FMX.TabControl,
  FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcNavigation_Model,
  sgcNavigation_FMX, sgcDashboard_KPI, sgcDashboard_KPI_FMX, sgcDashboard_FMX;

    tileOrders: TsgcFMXDashboardTile;
    tileRevenue: TsgcFMXDashboardTile;

```

