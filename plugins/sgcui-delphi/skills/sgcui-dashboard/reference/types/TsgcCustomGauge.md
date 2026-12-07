# TsgcCustomGauge

kind: class
unit: sgcGauges_Model

## Overview

**Unit:** sgcGauges_Model

The base class of the sixteen gauge models (twelve displays and the four input gauges), a TPersistent without a window. A host control creates the model of its type and returns it in its Gauge property; a program without a user interface creates the model itself, such as TsgcRadialGauge.Create, and frees it. A new model has one scale from 0 to 100 and one pointer.

### Example

A headless gauge with two pointers that counts its changes:

```pascal
uses
  SysUtils, Classes,
  sgcGauges_Types, sgcGauges_Model, sgcGauges_Radial;

type
  TGaugeWatcher = class
  public
    StaticChanges, DynamicChanges: Integer;
    procedure GaugeChange(Sender: TObject; aKind: TsgcGaugeChangeKind);
  end;

procedure TGaugeWatcher.GaugeChange(Sender: TObject;
  aKind: TsgcGaugeChangeKind);
begin
  if aKind = gckStatic then
    Inc(StaticChanges)
  else
    Inc(DynamicChanges);
end;

procedure TwoPointers(aWatcher: TGaugeWatcher);
var
  oGauge: TsgcRadialGauge;
begin
  oGauge := TsgcRadialGauge.Create;
  try
    oGauge.OnChange := aWatcher.GaugeChange;
    oGauge.BeginUpdate;
    try
      // one static OnChange for the whole block
      oGauge.Title := 'Pressure';
      oGauge.Units := 'bar';
      oGauge.Scales[0].Maximum := 10;
      oGauge.Pointers.Add.Kind := gpkMarker;
    finally
      oGauge.EndUpdate;
    end;
    oGauge.SetValue(0, 6.5, False); // dynamic only
    oGauge.SetValue(1, 8, False);
    WriteLn(oGauge.ValueToText(0, oGauge.Value)); // 6.5
    oGauge.SaveToSVG('pressure.svg', 200, 200);
  finally
    oGauge.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Clock: TsgcGaugeClockFunc` | [TsgcGaugeClockFunc](./TsgcGaugeClockFunc.md) | Public. A function that returns the time in milliseconds for the animation. nil uses the system clock. |
| `Owner: TPersistent` | `TPersistent` | Public. The host control, or nil for a headless model. |
| `Designing: Boolean` | `Boolean` | Public. Set by the hosts at design time, where nothing animates. |
| `FormatSettings: TFormatSettings` | `TFormatSettings` | Public. The settings of the value text and the labels, with '.' as the decimal separator by default. |
| `StaticStamp: Integer (read-only)` | `Integer` | Public, read only. Incremented by every static change; a host compares it to know whether its cached static layer is current. |
| `Scales: TsgcGaugeScales` | [TsgcGaugeScales](./TsgcGaugeScales.md) | The scales. See TsgcGaugeScale. Community uses only the first one. |
| `Pointers: TsgcGaugePointers` | [TsgcGaugePointers](./TsgcGaugePointers.md) | The pointers. See TsgcGaugePointer. Community uses only the first one. |
| `Thresholds: TsgcGaugeThresholds` | [TsgcGaugeThresholds](./TsgcGaugeThresholds.md) | The thresholds. See TsgcGaugeThreshold. |
| `Animation: TsgcGaugeAnimation` | [TsgcGaugeAnimation](./TsgcGaugeAnimation.md) | Enabled (default True), Duration in milliseconds (default 300) and Easing (default geCubicOut). |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | utDefault (default, follows the application theme), utLight or utDark. |
| `Title: string` | `string` | The caption of the gauge and its font. |
| `TitleFont: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) | The caption of the gauge and its font. |
| `Units: string` | `string` | The text drawn next to the value text. ValueToText does not append it. |
| `ShowValue: Boolean` | `Boolean` | Draws the value text. Default True. |
| `ValueFormat: string` | `string` | The FormatFloat mask of the value text. Empty uses the decimals of the major step of the scale. |
| `ValueFont: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) | The font of the value text. A Color of 0 follows the theme. |
| `BackgroundColor: TsgcUIColor` | `TsgcUIColor` | The colour behind the gauge and the colour of the face. 0 uses the theme. |
| `FaceColor: TsgcUIColor` | `TsgcUIColor` | The colour behind the gauge and the colour of the face. 0 uses the theme. |
| `Skin: string` | `string` | The name of a registered skin. Empty (the default) uses the default skin of the application, see Skins. |
| `SkinData: TsgcGaugeSkin` | [TsgcGaugeSkin](./TsgcGaugeSkin.md) | The skin settings of this gauge, applied over the named skin. A change is a static change. Assign copies Skin and SkinData. StaticStamp includes sgcGaugesSkinStamp, so a registry or default skin change redraws the static layer. |
| `Value: Double` | `Double` | The value of pointer 0, the same as SetValue(0, Value). |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TsgcGaugeChangeEvent` | [TsgcGaugeChangeEvent](./TsgcGaugeChangeEvent.md) | A change: gckStatic for the static layer, gckDynamic for a value or a pointer move. Called in the thread of the change. |
| `OnThreshold: TsgcGaugeThresholdEvent` | [TsgcGaugeThresholdEvent](./TsgcGaugeThresholdEvent.md) | A pointer crossed a threshold. On a model it is called in the thread that wrote the value; the controls call it in the main thread. |
| `OnFormatValue: TsgcGaugeFormatValueEvent` | [TsgcGaugeFormatValueEvent](./TsgcGaugeFormatValueEvent.md) | Replaces the value text. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
procedure SetValue(aPointer: Integer; aValue: Double; aAnimate: Boolean = True);
function DisplayValue(aPointer: Integer; aNowMs: Double): Double;
function DisplayEndValue(aPointer: Integer; aNowMs: Double): Double;
function IsAnimating(aNowMs: Double): Boolean;
function NextFrameMs(aNowMs: Double): Double;
function NowMs: Double;
function ValueToText(aPointer: Integer; aValue: Double): string;
function ActiveScaleCount: Integer;
function ActivePointerCount: Integer;
function PointerScale(aPointer: Integer): TsgcGaugeScale;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1; aNowMs: Double = -1);
procedure RenderStatic(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure RenderDynamic(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1; aNowMs: Double = -1);
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
function GetNamePath: string;
```

| Methods | Description |
| --- | --- |
| `BeginUpdate` | Collect the changes between them into one OnChange. |
| `EndUpdate` | Collect the changes between them into one OnChange. |
| `SetValue` | Writes the value of a pointer, with an animation when aAnimate and Animation.Enabled are True. Thread safe. |
| `DisplayValue` | The drawn value of a pointer at a time of the Clock, during an animation. |
| `IsAnimating` | Whether a pointer moves, and when the next timed frame (a blink, a clock tick) is due. |
| `NextFrameMs` | Whether a pointer moves, and when the next timed frame (a blink, a clock tick) is due. |
| `ValueToText` | The value text of a value, with ValueFormat and OnFormatValue. |
| `ActiveScaleCount` | The scales and pointers the edition draws, and the scale of a pointer. |
| `ActivePointerCount` | The scales and pointers the edition draws, and the scale of a pointer. |
| `PointerScale` | The scales and pointers the edition draws, and the scale of a pointer. |
| `Render` | Draw both layers, or one, on a TsgcUICanvas of aWidth x aHeight logical pixels at aScale. |
| `RenderStatic` | Draw both layers, or one, on a TsgcUICanvas of aWidth x aHeight logical pixels at aScale. |
| `RenderDynamic` | Draw both layers, or one, on a TsgcUICanvas of aWidth x aHeight logical pixels at aScale. |
| `SaveToPNG` | Save the gauge to a stream or a file at aWidth x aHeight logical pixels, at aScale. |
| `SaveToSVG` | Save the gauge to a stream or a file at aWidth x aHeight logical pixels, at aScale. |

## Method details

### BeginUpdate

Collect the changes between them into one OnChange.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Collect the changes between them into one OnChange.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### SetValue

Writes the value of a pointer, with an animation when aAnimate and Animation.Enabled are True. Thread safe.

```pascal
procedure SetValue(aPointer: Integer; aValue: Double; aAnimate: Boolean = True);
```

```cpp
void __fastcall SetValue(int aPointer, double aValue, bool aAnimate = True);
```

### DisplayValue

The drawn value of a pointer at a time of the Clock, during an animation.

```pascal
function DisplayValue(aPointer: Integer; aNowMs: Double): Double;
```

```cpp
double __fastcall DisplayValue(int aPointer, double aNowMs);
```

### IsAnimating

Whether a pointer moves, and when the next timed frame (a blink, a clock tick) is due.

```pascal
function IsAnimating(aNowMs: Double): Boolean;
```

```cpp
bool __fastcall IsAnimating(double aNowMs);
```

### NextFrameMs

Whether a pointer moves, and when the next timed frame (a blink, a clock tick) is due.

```pascal
function NextFrameMs(aNowMs: Double): Double;
```

```cpp
double __fastcall NextFrameMs(double aNowMs);
```

### ValueToText

The value text of a value, with ValueFormat and OnFormatValue.

```pascal
function ValueToText(aPointer: Integer; aValue: Double): string;
```

```cpp
UnicodeString __fastcall ValueToText(int aPointer, double aValue);
```

### ActiveScaleCount

The scales and pointers the edition draws, and the scale of a pointer.

```pascal
function ActiveScaleCount: Integer;
```

```cpp
int __fastcall ActiveScaleCount();
```

### ActivePointerCount

The scales and pointers the edition draws, and the scale of a pointer.

```pascal
function ActivePointerCount: Integer;
```

```cpp
int __fastcall ActivePointerCount();
```

### PointerScale

The scales and pointers the edition draws, and the scale of a pointer.

```pascal
function PointerScale(aPointer: Integer): TsgcGaugeScale;
```

```cpp
TsgcGaugeScale * __fastcall PointerScale(int aPointer);
```

### Render

Draw both layers, or one, on a TsgcUICanvas of aWidth x aHeight logical pixels at aScale.

```pascal
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1; aNowMs: Double = -1);
```

```cpp
void __fastcall Render(TsgcUICanvas * aCanvas, int aWidth, int aHeight, double aScale = 1, double aNowMs = -1);
```

### RenderStatic

Draw both layers, or one, on a TsgcUICanvas of aWidth x aHeight logical pixels at aScale.

```pascal
procedure RenderStatic(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall RenderStatic(TsgcUICanvas * aCanvas, int aWidth, int aHeight, double aScale = 1);
```

### RenderDynamic

Draw both layers, or one, on a TsgcUICanvas of aWidth x aHeight logical pixels at aScale.

```pascal
procedure RenderDynamic(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1; aNowMs: Double = -1);
```

```cpp
void __fastcall RenderDynamic(TsgcUICanvas * aCanvas, int aWidth, int aHeight, double aScale = 1, double aNowMs = -1);
```

### SaveToPNG

Save the gauge to a stream or a file at aWidth x aHeight logical pixels, at aScale.

```pascal
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall SaveToPNG(TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
```

### SaveToSVG

Save the gauge to a stream or a file at aWidth x aHeight logical pixels, at aScale.

```pascal
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall SaveToSVG(TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
```

