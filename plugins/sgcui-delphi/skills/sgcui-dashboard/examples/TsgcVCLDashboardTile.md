# TsgcVCLDashboardTile - Example

Extracted from `frmMain.pas` in the **Dashboard/Delphi/Basic** demo: the interface `uses` clause, the `TsgcVCLDashboardTile` instance declarations and the routines that use them.

API reference: [TsgcVCLDashboardTile](../reference/api/TsgcVCLDashboardTile.md)
Source demo: `Dashboard/Delphi/Basic` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcDashboard_KPI,
  sgcDashboard_KPI_VCL, sgcDashboard_VCL;

    tileRevenue: TsgcVCLDashboardTile;
    tileUsers: TsgcVCLDashboardTile;
    tileCPU: TsgcVCLDashboardTile;
    tileOrders: TsgcVCLDashboardTile;
    tileLog: TsgcVCLDashboardTile;
    tileServers: TsgcVCLDashboardTile;

```

