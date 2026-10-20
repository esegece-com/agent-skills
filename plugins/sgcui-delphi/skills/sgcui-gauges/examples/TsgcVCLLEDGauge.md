# TsgcVCLLEDGauge - Example

Extracted from `frmMain.pas` in the **Gauges/Delphi/DashboardGauges** demo: the interface `uses` clause, the `TsgcVCLLEDGauge` instance declarations and the routines that use them.

API reference: [TsgcVCLLEDGauge](../reference/api/TsgcVCLLEDGauge.md)
Source demo: `Gauges/Delphi/DashboardGauges` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls, Math,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcGauges_Types, sgcGauges_Model,
  sgcGauges_VCL, sgcDashboard_VCL;

    gService: TsgcVCLLEDGauge;

{ ... truncated, see the full demo at Gauges/Delphi/DashboardGauges/frmMain.pas }
```

