# TsgcVCLLEDGauge - Example

Extracted from `uGaugeAlarms.pas` in the **Gauges/Delphi/00.QuickStart/03.GaugeAlarms** demo: the interface `uses` clause, the `TsgcVCLLEDGauge` instance declarations and the routines that use them.

API reference: [TsgcVCLLEDGauge](../reference/api/TsgcVCLLEDGauge.md)
Source demo: `Gauges/Delphi/00.QuickStart/03.GaugeAlarms` (file `uGaugeAlarms.pas`)

```pascal
uses
  SysUtils, Classes, Controls, Forms, StdCtrls, ExtCtrls,
  // sgc
  sgcGauges_Model, sgcGauges_VCL;

    ledAlarm: TsgcVCLLEDGauge;

procedure TfrmGaugeAlarms.gBoilerThreshold(Sender: TObject;
  aThreshold: TsgcGaugeThreshold; aValue: Double; aRising: Boolean);
begin
  // the lamp follows the state of the threshold
  ledAlarm.Active := aThreshold.Active;
  { Gauge.ValueToText formats a number exactly like the value text of the
    gauge: ValueFormat '0.0' with a dot as the decimal separator }
  if aRising then
    memLog.Lines.Add(FormatDateTime('hh:nn:ss', Now) + '  ALARM, ' +
      gBoiler.Gauge.ValueToText(0, aValue) + ' is above ' +
      gBoiler.Gauge.ValueToText(0, aThreshold.Value))
  else
    memLog.Lines.Add(FormatDateTime('hh:nn:ss', Now) + '  normal, ' +
      gBoiler.Gauge.ValueToText(0, aValue) + ' is back below ' +
      gBoiler.Gauge.ValueToText(0, aThreshold.Value -
      aThreshold.Hysteresis));
end;

```

