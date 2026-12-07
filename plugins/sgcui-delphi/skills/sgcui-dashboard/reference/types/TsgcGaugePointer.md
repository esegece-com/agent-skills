# TsgcGaugePointer

kind: class
unit: sgcGauges_Model

## Overview

**Unit:** sgcGauges_Model

TsgcGaugePointer is an item of the Pointers collection (TsgcGaugePointers), TsgcGaugeThreshold an item of the Thresholds collection (TsgcGaugeThresholds), and TsgcGaugeAnimation the Animation property of a gauge.

### TsgcGaugePointer

| Property | Type | Description |
| --- | --- | --- |
| Kind | TsgcGaugePointerKind | gpkNeedle (default), gpkMarker, gpkBar or gpkRange (a band from Value to EndValue). |
| ScaleIndex | Integer | The scale the pointer uses. Default 0. |
| Value | Double | The value. Thread safe; writing it animates. |
| EndValue | Double | The end of a gpkRange pointer. Thread safe. |
| Origin | Double | Where a bar starts. Unset (NaN) means the scale Minimum. OriginValue returns the value in use. |
| Color | TsgcUIColor | The colour. 0 uses the theme. |
| Width, Length, Offset | Double | The size and position. Defaults 0.04, 0.9 and 0. |
| NeedleStyle | TsgcGaugeNeedleStyle | gndTapered (default), gndLine or gndArrow. |
| MarkerShape | TsgcGaugeMarkerShape | gmsTriangle (default), gmsCircle, gmsDiamond or gmsLine. |
| CapVisible | Boolean | Draws the cap over the pivot of a needle. Default True. |
| Visible | Boolean | Draws the pointer. Default True. |

### TsgcGaugeThreshold

| Property | Type | Description |
| --- | --- | --- |
| Value | Double | The value that is watched. |
| PointerIndex | Integer | The pointer that is watched. Default 0. |
| Direction | TsgcGaugeThresholdDirection | gtdRising (default), gtdFalling or gtdBoth. |
| Hysteresis | Double | How far the value must go back before the threshold can fire again. Default 0. |
| Color | TsgcUIColor | The colour of the threshold mark on the scale. 0 (default) draws no mark. |
| ValueColor | TsgcUIColor | The colour of the value text while the threshold is crossed. It applies to thresholds of pointer 0. |
| Enabled | Boolean | Default True. |
| Active | Boolean | Public, read only. True while the value is beyond the threshold. |

### TsgcGaugeAnimation

| Property | Type | Description |
| --- | --- | --- |
| Enabled | Boolean | Animates the pointer moves. Default True. |
| Duration | Integer | The length of a move in milliseconds. Default 300. |
| Easing | TsgcGaugeEasing | geLinear, geQuadOut, geCubicOut (default), geCubicInOut or geBackOut. |

### Example

```pascal
uses
  SysUtils, Classes,
  sgcGauges_Types, sgcGauges_Model, sgcGauges_Linear;

procedure ConfigurePointers(aGauge: TsgcLinearGauge);
var
  oPointer: TsgcGaugePointer;
  oThreshold: TsgcGaugeThreshold;
begin
  aGauge.BeginUpdate;
  try
    // pointer 0 is the bar of the linear gauge
    aGauge.Pointers[0].Color := $FF2A78D6;
    // a range pointer: a band from Value to EndValue
    oPointer := aGauge.Pointers.Add;
    oPointer.Kind := gpkRange;
    oPointer.Value := 40;
    oPointer.EndValue := 60;
    // a threshold on pointer 0 with a hysteresis of 2
    oThreshold := aGauge.Thresholds.Add;
    oThreshold.Value := 90;
    oThreshold.Direction := gtdBoth;
    oThreshold.Hysteresis := 2;
    oThreshold.Color := $FFE34948;
    oThreshold.ValueColor := $FFE34948;
    aGauge.Animation.Duration := 500;
    aGauge.Animation.Easing := geBackOut;
  finally
    aGauge.EndUpdate;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Kind: TsgcGaugePointerKind` | [TsgcGaugePointerKind](./TsgcGaugePointerKind.md) | gpkNeedle (default), gpkMarker, gpkBar or gpkRange (a band from Value to EndValue). |
| `ScaleIndex: Integer` | `Integer` | The scale the pointer uses. Default 0. |
| `Value: Double` | `Double` | The value. Thread safe; writing it animates. |
| `EndValue: Double` | `Double` | The end of a gpkRange pointer. Thread safe. |
| `Origin: Double` | `Double` | Where a bar starts. Unset (NaN) means the scale Minimum. OriginValue returns the value in use. |
| `Color: TsgcUIColor` | `TsgcUIColor` | The colour. 0 uses the theme. |
| `Width: Double` | `Double` | The size and position. Defaults 0.04, 0.9 and 0. |
| `Length: Double` | `Double` | The size and position. Defaults 0.04, 0.9 and 0. |
| `Offset: Double` | `Double` | The size and position. Defaults 0.04, 0.9 and 0. |
| `NeedleStyle: TsgcGaugeNeedleStyle` | [TsgcGaugeNeedleStyle](./TsgcGaugeNeedleStyle.md) | gndTapered (default), gndLine or gndArrow. |
| `MarkerShape: TsgcGaugeMarkerShape` | [TsgcGaugeMarkerShape](./TsgcGaugeMarkerShape.md) | gmsTriangle (default), gmsCircle, gmsDiamond or gmsLine. |
| `CapVisible: Boolean` | `Boolean` | Draws the cap over the pivot of a needle. Default True. |
| `Visible: Boolean` | `Boolean` | Draws the pointer. Default True. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Gauge: TsgcCustomGauge;
function OriginValue: Double;
```

