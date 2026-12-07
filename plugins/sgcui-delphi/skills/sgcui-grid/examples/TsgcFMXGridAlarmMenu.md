# TsgcFMXGridAlarmMenu - Example

Extracted from `HMI_MainFMX.pas` in the **Suite/FMX/HMI** demo: the interface `uses` clause, the `TsgcFMXGridAlarmMenu` instance declarations and the routines that use them.

API reference: [TsgcFMXGridAlarmMenu](../reference/api/TsgcFMXGridAlarmMenu.md)
Source demo: `Suite/FMX/HMI` (file `HMI_MainFMX.pas`)

```pascal
uses
{$IFDEF MSWINDOWS}
  Winapi.Windows,
{$ENDIF}
  System.SysUtils, System.Types, System.UITypes, System.Classes, FMX.Types,
  FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls, FMX.Objects,
  FMX.Layouts, FMX.Menus,
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcUICore_Theme_FMX, sgcUICore_ISA101,
  sgcGauges_Tank, sgcGauges_Symbol, sgcGauges_FMX, sgcDiagram_Types,
  sgcDiagram_Model, sgcDiagram_Status, sgcDiagram_FMX, sgcGrid_Alarm,
  sgcGrid_AlarmLink, sgcGrid_AlarmMenu_FMX, sgcGrid_FMX, sgcEditors_NumPad,
  sgcEditors_FMX_NumPad, HMI_Sim;

    mnuAlarms: TsgcFMXGridAlarmMenu;

procedure TFormHMI.DoRunChecks;
var
  oA, oB: THMISim;
  oDoc: TsgcDiagramDocument;
  oAlarm: TsgcGridAlarm;
  vEffects, vPipe: TsgcDiagramStatusEffects;
  vJSON, vFile: string;
  i, vRow, vChanges: Integer;
  vSame, vOpen: Boolean;
begin
  oDoc := vwDiagram.Diagram;
  vJSON := oDoc.SaveToJSON;
  vwDiagram.ZoomToFit;
  DoPump(300);
  // the simulator
  oA := THMISim.Create(CS_HMI_SEED);
  oB := THMISim.Create(CS_HMI_SEED);
  try
    vSame := True;
    for i := 1 to 300 do
    begin
      if i = 100 then
      begin
        oA.PumpRun := False;
        oB.PumpRun := False;
      end
      else if i = 180 then
      begin
        oA.PumpRun := True;
        oB.PumpRun := True;
      end;
      oA.Step;
      oB.Step;
      if (oA.Level1 <> oB.Level1) or (oA.Level2 <> oB.Level2) then
        vSame := False;
    end;
    DoCheck('the simulator is deterministic for a seed',
      vSame and (oA.StepCount = 300));
    oA.Reset(CS_HMI_SEED);
    oB.Reset(CS_HMI_SEED + 1);
    for i := 1 to 20 do
    begin
      oA.Step;
      oB.Step;
    end;
    DoCheck('another seed gives another sequence', oA.Level1 <> oB.Level1);
  finally
    oA.Free;
    oB.Free;
  end;
  // the P&ID stored in the form
  vSame := True;
  for i := 0 to oDoc.Nodes.Count - 1 do
    if (oDoc.Nodes[i].Shape <> dgsStencil) or
      (Pos('pid.', oDoc.Nodes[i].StencilId) <> 1) then
      vSame := False;
  DoCheck('the P&ID has 6 pid symbols and 5 pipes',
    vSame and (oDoc.Nodes.Count = 6) and (oDoc.Connectors.Count = 5));
  // the gauges follow the simulator
  for i := 1 to 5 do
    DoStep;
  DoCheck('the tank gauges follow the simulator',
    (Abs(gTank1.Value - FSim.Level1) < 1E-6) and
    (Abs(gTank2.Value - FSim.Level2) < 1E-6));
  DoCheck('the simulator takes the HH, H, L and LL limits of the tanks',
    gTank2.LimitHH.Enabled and gTank2.LimitLL.Enabled and
    (FSim.Limits2.HH = gTank2.LimitHH.Value) and
    (FSim.Limits2.L = gTank2.LimitL.Value));
  DoCheck('the setpoint knob shows the simulator setpoint',
    Abs(knbSetpoint.Value - FSim.Setpoint) < 1E-6);
  DoCheck('a running pump is on in the symbol gauge and in the P&ID',
    (gPump.State = gstOn) and DoEffects('P-101', vEffects) and
    (vEffects.State = dsqOn));
  DoCheck('the transfer pipe flows forward while the pump runs',
    (FSim.TransferFlow > 0) and DoEffects('L-3', vPipe) and
    (vPipe.Flow = dswForward));
  // the pump switch, as a user change
  swPump.Switch.Toggle;
  DoStep;
  DoCheck('the pump switch stops the pump and its symbol gauge',
    not FSim.PumpRun and (FSim.PumpState = hpsStopped) and
    (gPump.State = gstOff));
  DoCheck('the P&ID pump is off and the transfer pipe is stopped',
    DoEffects('P-101', vEffects) and (vEffects.State = dsqOff) and
    DoEffects('L-3', vPipe) and (vPipe.Flow = dswStopped));
  // a limit crossing: T-102 drains below L
  oAlarm := DoStepUntil('LAL-102', 200);
  DoCheck('the T-102 low limit raises LAL-102 unacknowledged, priority 2',
    (oAlarm <> nil) and (oAlarm.State = gasUnackActive) and
    (oAlarm.Priority = 2));
  DoCheck('the tank gauge is in its low limit',
    gTank2.Tank.LimitStateOf(gTank2.Value) = gtlLow);
  DoCheck('the P&ID tank carries the L status', DoEffects('T-102', vEffects) and
    (vEffects.Badge = 'L'));
  vRow := grdAlarms.Data.RowOfKey('LAL-102');
  DoCheck('the alarm is a row of the grid', vRow >= 0);
  // the alarm menu on the selected row (Rebuild builds the items as Popup
  // does, a real FireMonkey popup is modal)
  grdAlarms.SelectedRow := vRow;
  mnuAlarms.Rebuild;
  DoCheck('the menu offers Acknowledge for the selected alarm',
    (mnuAlarms.ItemsCount >= 4) and mnuAlarms.Items[0].Enabled);
  DoClickItem(mnuAlarms.Items[0]);
  oAlarm := almModel.Find('LAL-102');
  DoCheck('Acknowledge in the menu acknowledges the alarm', (oAlarm <> nil) and
    (oAlarm.State = gasAckActive) and (oAlarm.AckBy = 'operator'));
  mnuAlarms.Rebuild;
  DoClickItem(mnuAlarms.Items[2].Items[0]);
  oAlarm := almModel.Find('LAL-102');
  DoCheck('Shelve 15 minutes in the menu shelves the alarm', (oAlarm <> nil) and
    (oAlarm.State = gasShelved));
  mnuAlarms.Rebuild;
  vOpen := mnuAlarms.Items[3].Enabled;
  DoClickItem(mnuAlarms.Items[3]);
  oAlarm := almModel.Find('LAL-102');
  DoCheck('Unshelve in the menu brings the alarm back',
    vOpen and (oAlarm <> nil) and oAlarm.Active and
    (oAlarm.State <> gasShelved));
  // low low, then Acknowledge all
  oAlarm := DoStepUntil('LALL-102', 200);
  DoCheck('the T-102 low low limit raises LALL-102, priority 1',
    (oAlarm <> nil) and (oAlarm.State = gasUnackActive) and
    (oAlarm.Priority = 1));
  mnuAlarms.Rebuild;
  DoClickItem(mnuAlarms.Items[1]);
  DoCheck('Acknowledge all in the menu acknowledges every alarm',
    almModel.UnackCount = 0);
  // the pump back on: the low alarms return to normal
  swPump.Switch.Toggle;
  i := 0;
  while (almModel.Find('LAL-102') <> nil) and (i < 300) do
  begin
    DoStep;
    Inc(i);
  end;
  DoCheck('the pump restarts and the acknowledged low alarms clear',
    (FSim.PumpState = hpsRunning) and (almModel.Find('LAL-102') = nil) and
    (almModel.Find('LALL-102') = nil) and
    (grdAlarms.Data.RowOfKey('LAL-102') < 0));
  // the NumPad of the setpoint knob
  vChanges := FUserChanges;
  knbSetpoint.SetFocus;
  npSetpoint.Popup(knbSetpoint);
  vOpen := npSetpoint.IsOpen;
  npSetpoint.Model.PressKey(enkDigit9);
  npSetpoint.Model.PressKey(enkDigit0);
  npSetpoint.Model.PressKey(enkEnter);
  DoCheck('the NumPad opens on the setpoint knob', vOpen);
  DoCheck('a NumPad commit sets the setpoint as a user change',
    (FUserChanges = vChanges + 1) and (Abs(FSim.Setpoint - 90) < 1E-6) and
    (Abs(knbSetpoint.Value - 90) < 1E-6));
  DoCheck('the NumPad closes after the commit', not npSetpoint.IsOpen);
  // a setpoint above H fills T-102 over its high limit
  oAlarm := DoStepUntil('LAH-102', 400);
  DoCheck('a setpoint above the H limit raises LAH-102', (oAlarm <> nil) and
    oAlarm.Active);
  // the ISA-101 suite preset
  chkISA101.IsChecked := True;
  DoCheck('the ISA-101 preset is on and colours the alarm list',
    sgcUIISA101Active and (almLink.ResolveColor(gceShelved)
    = CS_UI_ISA101_ALARM_SHELVED));
  chkISA101.IsChecked := False;
  DoCheck('the ISA-101 preset is off again', not sgcUIISA101Active and
    (almLink.ResolveColor(gceShelved) = CS_SGC_GRID_ALARM_COLOR_SHELVED));
  // the binding
  DoCheck('the status binding never changes the P&ID document',
    (oDoc.SaveToJSON = vJSON) and not oDoc.CanUndo);
  DoCheck('the status changed event fires', FStatusUpdates > 0);
  DoCheck('the alarm list exports to JSON',
    Pos('LAH-102', almModel.SaveToJSON) > 0);
  // the window
  DoPump(300);
  vFile := ChangeFileExt(FTestFile, '') + '_window.png';
  DoSnapshot(vFile);
  DoCheck('the window snapshot is written', FileExists(vFile));
  System.SysUtils.DeleteFile(vFile);
end;

```

