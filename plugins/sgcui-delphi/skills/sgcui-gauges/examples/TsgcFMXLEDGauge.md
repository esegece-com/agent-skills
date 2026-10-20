# TsgcFMXLEDGauge - Example

Extracted from `frmMain.pas` in the **Gauges/Delphi/GalleryFMX** demo: the interface `uses` clause, the `TsgcFMXLEDGauge` instance declarations and the routines that use them.

API reference: [TsgcFMXLEDGauge](../reference/api/TsgcFMXLEDGauge.md)
Source demo: `Gauges/Delphi/GalleryFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes, System.Math,
  System.IOUtils, FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics,
  FMX.StdCtrls, FMX.Objects, FMX.Layouts, FMX.ListBox, FMX.Memo,
  FMX.ScrollBox, FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcGauges_Types, sgcGauges_Model, sgcGauges_Annunciator,
  sgcGauges_FMX;

    gLED: TsgcFMXLEDGauge;

procedure TFormMain.DoSetupGauges;
var
  oScale: TsgcGaugeScale;
  oRange: TsgcGaugeRange;
  oThreshold: TsgcGaugeThreshold;
begin
  // the styles, titles and annunciator tiles are set at design time; the
  // scales, ranges and the threshold are set here

  // speed: 0 to 240 km/h, a red zone and an alarm threshold at 200 km/h
  oScale := gRadial.Scales[0];
  oScale.Maximum := 240;
  oScale.MajorInterval := 40;
  oRange := oScale.Ranges.Add;
  oRange.StartValue := CS_SPEED_ALARM;
  oRange.EndValue := 240;
  oRange.Color := CS_RED;
  oThreshold := gRadial.Thresholds.Add;
  oThreshold.Value := CS_SPEED_ALARM;
  oThreshold.Direction := gtdBoth;
  oThreshold.Hysteresis := CS_SPEED_HYSTERESIS;
  oThreshold.ValueColor := CS_RED;

  // bullet: the qualitative bands and the target
  oScale := gLinear.Scales[0];
  oRange := oScale.Ranges.Add;
  oRange.StartValue := 0;
  oRange.EndValue := 60;
  oRange.Color := $33808080;
  oRange := oScale.Ranges.Add;
  oRange.StartValue := 60;
  oRange.EndValue := 85;
  oRange.Color := $55808080;
  oRange := oScale.Ranges.Add;
  oRange.StartValue := 85;
  oRange.EndValue := 100;
  oRange.Color := $77808080;
  gLinear.Target := 80;

  // LED bar: green, then amber and red segments at the top of the scale
  oScale := gLEDBar.Scales[0];
  oRange := oScale.Ranges.Add;
  oRange.StartValue := 0;
  oRange.EndValue := 70;
  oRange.Color := CS_GREEN;
  oRange := oScale.Ranges.Add;
  oRange.StartValue := 70;
  oRange.EndValue := 90;
  oRange.Color := CS_AMBER;
  oRange := oScale.Ranges.Add;
  oRange.StartValue := 90;
  oRange.EndValue := 100;
  oRange.Color := CS_RED;

  // the alarm LED is red
  gLED.OnColor := CS_RED;
end;

procedure TFormMain.DoArrange;
var
  i: Integer;
  vX, vY, vRow, vWidth, vAvailable: Single;
  oCaption: TLabel;
  oGauge: TsgcFMXCustomGauge;
  vGauges: array [0 .. 9] of TsgcFMXCustomGauge;
  vCaptions: array [0 .. 9] of TLabel;
  vWidths: array [0 .. 9] of Single;
  vHeights: array [0 .. 9] of Single;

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
  vAvailable := vsbGauges.Width - 20;
  vX := CS_MARGIN;
  vY := CS_MARGIN;
  vRow := 0;
  for i := 0 to 9 do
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

{ ... truncated, see the full demo at Gauges/Delphi/GalleryFMX/frmMain.pas }
```

