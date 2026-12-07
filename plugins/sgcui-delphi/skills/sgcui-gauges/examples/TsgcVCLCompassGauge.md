# TsgcVCLCompassGauge - Example

Extracted from `frmMain.pas` in the **Gauges/Delphi/Gallery** demo: the interface `uses` clause, the `TsgcVCLCompassGauge` instance declarations and the routines that use them.

API reference: [TsgcVCLCompassGauge](../reference/api/TsgcVCLCompassGauge.md)
Source demo: `Gauges/Delphi/Gallery` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls, Math,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcGauges_Types, sgcGauges_Model,
  sgcGauges_Annunciator, sgcGauges_Input, sgcGauges_VCL, sgcGauges_Skin;

    gCompass: TsgcVCLCompassGauge;

{ ... truncated, see the full demo at Gauges/Delphi/Gallery/frmMain.pas }
```

