# TsgcVCLRadialGauge - Example

Extracted from `uHelloGauge.pas` in the **Gauges/Delphi/00.QuickStart/01.HelloGauge** demo: the interface `uses` clause, the `TsgcVCLRadialGauge` instance declarations and the routines that use them.

API reference: [TsgcVCLRadialGauge](../reference/api/TsgcVCLRadialGauge.md)
Source demo: `Gauges/Delphi/00.QuickStart/01.HelloGauge` (file `uHelloGauge.pas`)

```pascal
uses
  SysUtils, Classes, Controls, Forms, StdCtrls, ExtCtrls, ComCtrls,
  // sgc
  sgcGauges_VCL;

    Gauge: TsgcVCLRadialGauge;

procedure TfrmHelloGauge.tbSpeedChange(Sender: TObject);
begin
  // Value is a Double: the gauge accepts any number inside its scale and
  // clamps the ones outside it
  Gauge.Value := tbSpeed.Position;
end;

```

