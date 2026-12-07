# TsgcVCLPushButtonGauge - Example

Extracted from `frmMain.pas` in the **Gauges/Delphi/Gallery** demo: the interface `uses` clause, the `TsgcVCLPushButtonGauge` instance declarations and the routines that use them.

API reference: [TsgcVCLPushButtonGauge](../reference/api/TsgcVCLPushButtonGauge.md)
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

    gButton: TsgcVCLPushButtonGauge;

{ ... truncated, see the full demo at Gauges/Delphi/Gallery/frmMain.pas }
```

