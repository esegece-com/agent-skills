# TsgcFMXLinearGauge - Example

Extracted from `uGaugeScales.pas` in the **Gauges/FMX/00.QuickStart/02.GaugeScales** demo: the interface `uses` clause, the `TsgcFMXLinearGauge` instance declarations and the routines that use them.

API reference: [TsgcFMXLinearGauge](../reference/api/TsgcFMXLinearGauge.md)
Source demo: `Gauges/FMX/00.QuickStart/02.GaugeScales` (file `uGaugeScales.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Dialogs, FMX.Controls.Presentation, FMX.Layouts, System.SysUtils,
  System.Classes, FMX.Controls, FMX.Forms, FMX.StdCtrls,
  // sgc
  sgcGauges_FMX;

    gTemperature: TsgcFMXLinearGauge;

```

