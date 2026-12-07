# TsgcFMXToggleSwitchGauge - Example

Extracted from `uGaugeMonitorApp.pas` in the **Gauges/FMX/00.QuickStart/05.GaugeMonitorApp** demo: the interface `uses` clause, the `TsgcFMXToggleSwitchGauge` instance declarations and the routines that use them.

API reference: [TsgcFMXToggleSwitchGauge](../reference/api/TsgcFMXToggleSwitchGauge.md)
Source demo: `Gauges/FMX/00.QuickStart/05.GaugeMonitorApp` (file `uGaugeMonitorApp.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Controls.Presentation, FMX.Layouts, System.SysUtils, System.Classes,
  FMX.Controls, FMX.Forms, FMX.StdCtrls, FMX.Dialogs,
  // sgc
  sgcGauges_Model, sgcGauges_FMX;

    swRun: TsgcFMXToggleSwitchGauge;

procedure TfrmGaugeMonitorApp.FormCreate(Sender: TObject);
begin
  // the starting state of the simulation
  FLevel := 89;
  FFlow := CS_MAX_FLOW * knbSpeed.Value / 100;
  FRuntimeMs := 12310 * 1000; // 3:25:10 of running time so far
  gTank.Value := FLevel;
  gFlow.Value := FFlow;
  gRuntime.Value := FRuntimeMs div 1000;
  // Active of a LED is not stored in the DFM, it is always set in code
  ledPump.Active := swRun.Checked;
  lblStatus.Text := 'Level normal';
end;

procedure TfrmGaugeMonitorApp.swRunChange(Sender: TObject);
begin
  ledPump.Active := swRun.Checked;
end;

procedure TfrmGaugeMonitorApp.tmrSimTimer(Sender: TObject);
var
  vInflow, vTarget: Double;
begin
  Inc(FStep);
  // the inflow changes slowly between 14 and 22 m3/h
  vInflow := 18 + 4 * Sin(FStep * 0.02);
  // the pump follows the knob with a short delay; a stopped pump gives 0
  if swRun.Checked then
    vTarget := CS_MAX_FLOW * knbSpeed.Value / 100
  else
    vTarget := 0;
  FFlow := FFlow + (vTarget - FFlow) * 0.2;
  // the level rises when more water comes in than the pump takes out
  FLevel := FLevel + (vInflow - FFlow) * 0.05;
  if FLevel < 0 then
    FLevel := 0;
  if FLevel > 100 then
    FLevel := 100;
  if swRun.Checked then
    Inc(FRuntimeMs, Integer(tmrSim.Interval));

  // write the new readings: the gauges animate and check the threshold
  gFlow.Value := FFlow;
  gTank.Value := FLevel;
  gRuntime.Value := FRuntimeMs div 1000;
end;

```

