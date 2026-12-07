# TsgcFMXRadialGauge - Example

Extracted from `uHelloGauge.pas` in the **Gauges/FMX/00.QuickStart/01.HelloGauge** demo: the interface `uses` clause, the `TsgcFMXRadialGauge` instance declarations and the routines that use them.

API reference: [TsgcFMXRadialGauge](../reference/api/TsgcFMXRadialGauge.md)
Source demo: `Gauges/FMX/00.QuickStart/01.HelloGauge` (file `uHelloGauge.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Dialogs, FMX.Controls.Presentation, FMX.Layouts, System.SysUtils,
  System.Classes, FMX.Controls, FMX.Forms, FMX.StdCtrls,
  // sgc
  sgcGauges_FMX;

    Gauge: TsgcFMXRadialGauge;

procedure TfrmHelloGauge.tbSpeedChange(Sender: TObject);
begin
  // Value is a Double: the gauge accepts any number inside its scale and
  // clamps the ones outside it
  Gauge.Value := Round(tbSpeed.Value);
end;

```

