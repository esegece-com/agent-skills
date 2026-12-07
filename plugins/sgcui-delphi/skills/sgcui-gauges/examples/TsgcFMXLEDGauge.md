# TsgcFMXLEDGauge - Example

Extracted from `uGaugeAlarms.pas` in the **Gauges/FMX/00.QuickStart/03.GaugeAlarms** demo: the interface `uses` clause, the `TsgcFMXLEDGauge` instance declarations and the routines that use them.

API reference: [TsgcFMXLEDGauge](../reference/api/TsgcFMXLEDGauge.md)
Source demo: `Gauges/FMX/00.QuickStart/03.GaugeAlarms` (file `uGaugeAlarms.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Dialogs, FMX.Controls.Presentation, FMX.Layouts, FMX.Memo,
  FMX.ScrollBox, FMX.Memo.Types, System.SysUtils, System.Classes,
  FMX.Controls, FMX.Forms, FMX.StdCtrls,
  // sgc
  sgcGauges_Model, sgcGauges_FMX;

    ledAlarm: TsgcFMXLEDGauge;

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
      gBoiler.Gauge.ValueToText(0, aThreshold.Value - aThreshold.Hysteresis));
end;

```

