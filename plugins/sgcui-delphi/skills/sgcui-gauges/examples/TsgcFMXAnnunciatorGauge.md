# TsgcFMXAnnunciatorGauge - Example

Extracted from `frmMain.pas` in the **Gauges/FMX/Gallery** demo: the interface `uses` clause, the `TsgcFMXAnnunciatorGauge` instance declarations and the routines that use them.

API reference: [TsgcFMXAnnunciatorGauge](../reference/api/TsgcFMXAnnunciatorGauge.md)
Source demo: `Gauges/FMX/Gallery` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes, System.Math,
  System.IOUtils, FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics,
  FMX.StdCtrls, FMX.Objects, FMX.Layouts, FMX.ListBox, FMX.Memo,
  FMX.ScrollBox, FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcGauges_Types, sgcGauges_Model, sgcGauges_Annunciator,
  sgcGauges_Input, sgcGauges_FMX, sgcGauges_Skin;

    gAlarms: TsgcFMXAnnunciatorGauge;

procedure TFormMain.DoArrange;
var
  i: Integer;
  vX, vY, vRow, vWidth, vAvailable: Single;
  oCaption: TLabel;
  oGauge: TsgcFMXCustomGauge;
  vGauges: array [0 .. 13] of TsgcFMXCustomGauge;
  vCaptions: array [0 .. 13] of TLabel;
  vWidths: array [0 .. 13] of Single;
  vHeights: array [0 .. 13] of Single;

  procedure DoItem(aIndex: Integer; aCaption: TLabel;
    aGauge: TsgcFMXCustomGauge; aWidth, aHeight: Single);
  begin
    vCaptions[aIndex] := aCaption;
    vGauges[aIndex] := aGauge;
    vWidths[aIndex] := aWidth;
    vHeights[aIndex] := aHeight;
  end;

begin
  // a flow layout: the gauges fill a row from left to right and wrap when
  // the next one does not fit, so a phone shows one or two per row
  DoItem(0, lblRadial, gRadial, 200, 200);
  DoItem(1, lblRing, gRing, 200, 200);
  DoItem(2, lblCompass, gCompass, 200, 200);
  DoItem(3, lblClock, gClock, 200, 200);
  DoItem(4, lblVU, gVU, 200, 200);
  DoItem(5, lblLED, gLED, 200, 110);
  DoItem(6, lblLinear, gLinear, 400, 110);
  DoItem(7, lblDigital, gDigital, 400, 110);
  DoItem(8, lblLEDBar, gLEDBar, 400, 90);
  DoItem(9, lblAlarms, gAlarms, 400, 150);
  DoItem(10, lblKnob, gKnob, 200, 200);
  DoItem(11, lblSlider, gSlider, 400, 110);
  DoItem(12, lblSwitch, gSwitch, 200, 110);
  DoItem(13, lblButton, gButton, 200, 110);
  vAvailable := vsbGauges.Width - 20;
  vX := CS_MARGIN;
  vY := CS_MARGIN;
  vRow := 0;
  for i := 0 to 13 do
  begin
    oCaption := vCaptions[i];
    oGauge := vGauges[i];
    vWidth := Min(vWidths[i], Max(80, vAvailable - 2 * CS_MARGIN));
    if (vX > CS_MARGIN) and (vX + vWidth > vAvailable) then
    begin
      vX := CS_MARGIN;
      vY := vY + vRow + CS_MARGIN;
      vRow := 0;
    end;
    oCaption.SetBounds(vX, vY, vWidth, CS_CAPTION);
    oGauge.SetBounds(vX, vY + CS_CAPTION, vWidth, vHeights[i]);
    vRow := Max(vRow, CS_CAPTION + vHeights[i]);
    vX := vX + vWidth + CS_MARGIN * 2;
  end;
end;

procedure TFormMain.DoSimulateStep;
var
  vStep: Double;
  oTile: TsgcGaugeAnnunciatorTile;
begin
  // a deterministic sequence, so a test run always sees the same values
  Inc(FStep);
  vStep := FStep;
  DoSetValue(gRadial, 120 + 110 * Sin(vStep * 0.9), True);
  DoSetValue(gRing, (FStep * 7) mod 101, True);
  DoSetValue(gCompass, (FStep * 37) mod 360, True);
  DoSetValue(gVU, -20 + 23 * Abs(Sin(vStep * 1.3)), True);
  DoSetValue(gLinear, 40 + 55 * Abs(Sin(vStep * 0.5)), True);
  DoSetValue(gDigital, 50 + Sin(vStep * 0.8), True);
  DoSetValue(gLEDBar, 50 + 45 * Sin(vStep * 1.1), True);
  // the communication tile turns to advisory every fifth step
  if FStep mod 5 = 0 then
  begin
    oTile := gAlarms.Tiles[CS_TILE_COMMS];
    if oTile.State = gasNormal then
      oTile.State := gasAdvisory
    else
      oTile.State := gasNormal;
  end;
end;

procedure TFormMain.gRadialThreshold(Sender: TObject;
  aThreshold: TsgcGaugeThreshold; aValue: Double; aRising: Boolean);
begin
  // always called in the main thread
  Inc(FThresholdCount);
  gLED.Active := aRising;
  gLED.Blink := aRising;
  if aRising then
  begin
    gAlarms.Tiles[CS_TILE_SPEED].State := gasAlarm;
    DoLog('gRadial.OnThreshold: above ' + FormatFloat('0', aThreshold.Value)
      + ' km/h at ' + FormatFloat('0.0', aValue));
  end
  else
  begin
    gAlarms.Tiles[CS_TILE_SPEED].State := gasNormal;
    DoLog('gRadial.OnThreshold: back below ' +
      FormatFloat('0', aThreshold.Value - aThreshold.Hysteresis) + ' km/h at '
      + FormatFloat('0.0', aValue));
  end;
end;

procedure TFormMain.gAlarmsTileClick(Sender: TObject; aIndex: Integer);
begin
  Inc(FTileClicks);
  // a warning or an alarm stops flashing once it is acknowledged
  gAlarms.Acknowledge(aIndex);
  DoLog('gAlarms.OnTileClick: ' + gAlarms.Tiles[aIndex].Caption);
end;

function TFormMain.DoFindTile(aIndex: Integer; out aX, aY: Single): Boolean;
var
  x, y: Single;
  vCount: Integer;
  vSumX, vSumY: Double;
begin
  // the centre of the local points that TileAt maps to tile aIndex
  vCount := 0;
  vSumX := 0;
  vSumY := 0;
  y := 0;
  while y < gAlarms.Height do
  begin
    x := 0;
    while x < gAlarms.Width do
    begin
      if gAlarms.TileAt(x, y) = aIndex then
      begin
        Inc(vCount);
        vSumX := vSumX + x;
        vSumY := vSumY + y;
      end;
      x := x + 2;
    end;
    y := y + 2;
  end;
  Result := vCount > 0;
  if Result then
  begin
    aX := vSumX / vCount;
    aY := vSumY / vCount;
  end
  else
  begin
    aX := -1;
    aY := -1;
  end;
end;

{ ... truncated, see the full demo at Gauges/FMX/Gallery/frmMain.pas }
```

