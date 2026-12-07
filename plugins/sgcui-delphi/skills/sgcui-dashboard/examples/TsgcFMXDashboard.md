# TsgcFMXDashboard - Example

Extracted from `uHelloDashboard.pas` in the **Dashboard/FMX/00.QuickStart/01.HelloDashboard** demo: the interface `uses` clause, the `TsgcFMXDashboard` instance declarations and the routines that use them.

API reference: [TsgcFMXDashboard](../reference/api/TsgcFMXDashboard.md)
Source demo: `Dashboard/FMX/00.QuickStart/01.HelloDashboard` (file `uHelloDashboard.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Variants, FMX.Types,
  FMX.Graphics, FMX.Dialogs, FMX.StdCtrls, FMX.Controls.Presentation,
  System.Classes, FMX.Controls, FMX.Forms,
  // sgc
  sgcDashboard_KPI_FMX, sgcDashboard_FMX;

    Dashboard: TsgcFMXDashboard;

```

