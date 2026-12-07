# TsgcFMXDigitalGauge - Example

Extracted from `uGaugeSkins.pas` in the **Gauges/FMX/00.QuickStart/04.GaugeSkins** demo: the interface `uses` clause, the `TsgcFMXDigitalGauge` instance declarations and the routines that use them.

API reference: [TsgcFMXDigitalGauge](../reference/api/TsgcFMXDigitalGauge.md)
Source demo: `Gauges/FMX/00.QuickStart/04.GaugeSkins` (file `uGaugeSkins.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Dialogs, FMX.Controls.Presentation, FMX.ListBox, FMX.Layouts,
  System.SysUtils, System.Classes, FMX.Controls, FMX.Forms, FMX.StdCtrls,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcGauges_Skin, sgcGauges_FMX;

    gOdometer: TsgcFMXDigitalGauge;

```

