# TsgcFMXTankGauge - Example

Extracted from `HMI_MainFMX.pas` in the **Suite/FMX/HMI** demo: the interface `uses` clause, the `TsgcFMXTankGauge` instance declarations and the routines that use them.

API reference: [TsgcFMXTankGauge](../reference/api/TsgcFMXTankGauge.md)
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

    gTank1: TsgcFMXTankGauge;
    gTank2: TsgcFMXTankGauge;

procedure TFormHMI.FormCreate(Sender: TObject);
begin
  // the limits of the alarms are those of the tank gauges
  FSim := THMISim.Create(CS_HMI_SEED);
  FSim.Limits1 := DoLimitsOf(gTank1);
  FSim.Limits2 := DoLimitsOf(gTank2);
  FSim.PumpRun := swPump.Checked;
  FSim.Alarms := almModel;
  // the value of an input gauge is not streamed: the simulator setpoint
  knbSetpoint.Value := FSim.Setpoint;
  DoShowSim;
  // hidden switches used by the build verification:
  // /snapshot <file.png> saves the window to a PNG file and exits;
  // /test [file.txt] (or --test) runs the checks, writes one PASS or FAIL
  // line per check to the file and to the standard output and exits with
  // 0 when every check passed, else 1
  if (ParamCount >= 2) and SameText(ParamStr(1), '/snapshot') then
  begin
    FSnapshotFile := ParamStr(2);
    tmrSnapshot.Enabled := True;
  end
  else if (ParamCount >= 1) and (SameText(ParamStr(1), '/test') or
    SameText(ParamStr(1), '--test')) then
  begin
    // the checks drive the simulator themselves
    tmrProcess.Enabled := False;
    if ParamCount >= 2 then
      FTestFile := ParamStr(2)
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'hmifmx_test.txt';
    tmrTest.Enabled := True;
  end;
end;

function TFormHMI.DoLimitsOf(aTank: TsgcFMXTankGauge): THMITankLimits;
begin
  Result.HH := aTank.LimitHH.Value;
  Result.H := aTank.LimitH.Value;
  Result.L := aTank.LimitL.Value;
  Result.LL := aTank.LimitLL.Value;
  Result.Hysteresis := aTank.LimitHysteresis;
end;

function TFormHMI.DoLimitWord(aTank: TsgcFMXTankGauge; aLevel: Double): string;
begin
  // the field of the status rules of the tanks
  case aTank.Tank.LimitStateOf(aLevel) of
    gtlHighHigh:
      Result := 'HH';
    gtlHigh:
      Result := 'H';
    gtlLow:
      Result := 'L';
    gtlLowLow:
      Result := 'LL';
  else
    Result := 'normal';
  end;
end;

procedure TFormHMI.DoShowSim;
const
  CS_VALVE_STATES: array [Boolean] of TsgcGaugeSymbolState =
    (gstClosed, gstOpen);
  CS_PUMP_STATES: array [THMIPumpState] of TsgcGaugeSymbolState = (gstOff,
    gstOn, gstFault);
var
  vTransfer: Boolean;
begin
  // the gauges
  gTank1.Value := FSim.Level1;
  gTank2.Value := FSim.Level2;
  gFeedValve.State := CS_VALVE_STATES[FSim.FeedOpen];
  gPump.State := CS_PUMP_STATES[FSim.PumpState];
  gTransferValve.State := CS_VALVE_STATES[FSim.TransferOpen];
  // the P&ID: the Data of every symbol and pipe is its key
  vTransfer := FSim.TransferFlow > 0;
  stbPlant.SetValue('T-101', 'level', Round(FSim.Level1));
  stbPlant.SetValue('T-101', 'limit', DoLimitWord(gTank1, FSim.Level1));
  stbPlant.SetValue('T-102', 'level', Round(FSim.Level2));
  stbPlant.SetValue('T-102', 'limit', DoLimitWord(gTank2, FSim.Level2));
  stbPlant.SetValue('P-101', 'state', CS_PUMP_WORDS[FSim.PumpState]);
  stbPlant.SetValue('XV-101', 'state', CS_VALVE_WORDS[FSim.FeedOpen]);
  stbPlant.SetValue('XV-102', 'state', CS_VALVE_WORDS[FSim.TransferOpen]);
  stbPlant.SetValue('L-1', 'flow', CS_FLOW_WORDS[FSim.FeedFlow > 0]);
  stbPlant.SetValue('L-2', 'flow', CS_FLOW_WORDS[vTransfer]);
  stbPlant.SetValue('L-3', 'flow', CS_FLOW_WORDS[vTransfer]);
  stbPlant.SetValue('L-4', 'flow', CS_FLOW_WORDS[vTransfer]);
  stbPlant.SetValue('L-5', 'flow', CS_FLOW_WORDS[FSim.OutFlow > 0]);
  // apply now instead of waiting for the queued flush
  stbPlant.Flush;
  lblStatus.Text := Format('Step %d    T-101 %.0f %%    T-102 %.0f %%    ' +
    'Setpoint %.0f %%    Unacknowledged alarms %d',
    [FSim.StepCount, FSim.Level1, FSim.Level2, FSim.Setpoint,
    almModel.UnackCount]);
end;

{ ... truncated, see the full demo at Suite/FMX/HMI/HMI_MainFMX.pas }
```

