# TsgcCustomInputGauge

kind: class
unit: sgcGauges_Input

## Overview

**Unit:** sgcGauges_Input (.NET: namespace esegece.sgcGauges)

The base class of the four input gauge models, a TsgcCustomGauge that takes keys, pointer input and the wheel. It is framework neutral: the hosts forward the keyboard as TsgcGaugeInputKey, the pointer in device pixels of the last render and the wheel in notches, and the model changes its value. TsgcCustomRangeInputGauge (knob, slider) and TsgcCustomCheckInputGauge (toggle switch, push button) descend from it. The input controls return their model as TsgcCustomInputGauge in their Input property. In every edition. See Input gauges.

### Types

- **TsgcGaugeInputKey**: gikLeft, gikRight, gikUp, gikDown, gikPageUp, gikPageDown, gikHome, gikEnd, gikSpace, gikEnter.
- **TsgcGaugeButtonMode**: gbmMomentary (Checked while pressed), gbmLatching (each press toggles).

### Protected methods

A new input gauge overrides the virtual DoUserChange, DoKeyDown, DoKeyUp, DoPointerDown, DoPointerMove, DoPointerUp, DoWheel and DoCancelKeys. DoCancelKeys is called by PointerCancel to end a press held with the keyboard; TsgcPushButtonGauge overrides it to release the button.

### Example

A headless knob driven with keys, counting the user changes:

```pascal
uses
  SysUtils, Classes,
  sgcGauges_Input;

type
  TKnobWatcher = class
  public
    UserChanges: Integer;
    procedure KnobUserChange(Sender: TObject);
  end;

procedure TKnobWatcher.KnobUserChange(Sender: TObject);
begin
  Inc(UserChanges);
end;

function DriveKnob(aWatcher: TKnobWatcher): Double;
var
  oKnob: TsgcKnobGauge;
begin
  oKnob := TsgcKnobGauge.Create;
  try
    oKnob.Animation.Enabled := False;
    oKnob.Step := 5;
    oKnob.OnUserChange := aWatcher.KnobUserChange;
    // code: no OnUserChange
    oKnob.Value := 20;
    // the user: Right adds one step, PageUp a tenth of the range
    oKnob.KeyDown(gikRight);
    oKnob.KeyDown(gikPageUp);
    // ReadOnly ignores the user, not the code
    oKnob.ReadOnly := True;
    oKnob.KeyDown(gikRight);
    Result := oKnob.Value; // 35, aWatcher.UserChanges = 2
  finally
    oKnob.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Dragging: Boolean (read-only)` | `Boolean` | Public, read only. True while a pointer press is active. |
| `RightToLeft: Boolean` | `Boolean` | Public. Set by the host from its direction. Mirrors a horizontal slider, the switch and the LED of the button. The knob ignores it. |
| `ReadOnly: Boolean` | `Boolean` | Published. Ignores the user input, not the code. Setting it True cancels a drag. Default False. |
| `Clock: TsgcGaugeClockFunc` | [TsgcGaugeClockFunc](./TsgcGaugeClockFunc.md) |  |
| `Owner: TPersistent` | `TPersistent` |  |
| `Designing: Boolean` | `Boolean` |  |
| `FormatSettings: TFormatSettings` | `TFormatSettings` |  |
| `StaticStamp: Integer (read-only)` | `Integer` |  |
| `Scales: TsgcGaugeScales` | [TsgcGaugeScales](./TsgcGaugeScales.md) |  |
| `Pointers: TsgcGaugePointers` | [TsgcGaugePointers](./TsgcGaugePointers.md) |  |
| `Thresholds: TsgcGaugeThresholds` | [TsgcGaugeThresholds](./TsgcGaugeThresholds.md) |  |
| `Animation: TsgcGaugeAnimation` | [TsgcGaugeAnimation](./TsgcGaugeAnimation.md) |  |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |  |
| `Title: string` | `string` |  |
| `TitleFont: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |  |
| `Units: string` | `string` |  |
| `ShowValue: Boolean` | `Boolean` |  |
| `ValueFormat: string` | `string` |  |
| `ValueFont: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |  |
| `BackgroundColor: TsgcUIColor` | `TsgcUIColor` |  |
| `FaceColor: TsgcUIColor` | `TsgcUIColor` |  |
| `Skin: string` | `string` |  |
| `SkinData: TsgcGaugeSkin` | [TsgcGaugeSkin](./TsgcGaugeSkin.md) |  |
| `Value: Double` | `Double` |  |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnUserChange: TNotifyEvent` | `TNotifyEvent` | Public. A change made by the user: keyboard, pointer, wheel or accessibility. A write of Value or Checked from code never fires it. The controls own this event and publish it as OnChange. On .NET it is a delegate property of type TsgcUINotifyEvent. |
| `OnChange: TsgcGaugeChangeEvent` | [TsgcGaugeChangeEvent](./TsgcGaugeChangeEvent.md) |  |
| `OnThreshold: TsgcGaugeThresholdEvent` | [TsgcGaugeThresholdEvent](./TsgcGaugeThresholdEvent.md) |  |
| `OnFormatValue: TsgcGaugeFormatValueEvent` | [TsgcGaugeFormatValueEvent](./TsgcGaugeFormatValueEvent.md) |  |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function KeyDown(aKey: TsgcGaugeInputKey): Boolean;
function KeyUp(aKey: TsgcGaugeInputKey): Boolean;
function PointerDown(aX, aY: Double): Boolean;
function PointerMove(aX, aY: Double): Boolean;
function PointerUp(aX, aY: Double): Boolean;
procedure PointerCancel;
procedure AddUserChangeListener(aListener: TNotifyEvent);
procedure RemoveUserChangeListener(aListener: TNotifyEvent);
function Wheel(aDelta: Integer): Boolean;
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
| `KeyDown` | Forward a key. True when the key was used, so the host marks it handled. |
| `KeyUp` | Forward a key. True when the key was used, so the host marks it handled. |
| `PointerDown` | A press at a point in device pixels of the last render. True when the press starts a drag or a press, so the host captures the pointer. |
| `PointerMove` | Move and release of the pointer, in the same pixels. |
| `PointerUp` | Move and release of the pointer, in the same pixels. |
| `PointerCancel` | Ends a pointer drag and a press held with the keyboard, when the host loses the focus or the capture. A momentary button is released and fires OnUserChange; a latching button does not toggle. |
| `AddUserChangeListener` | More handlers of the user changes, called after OnUserChange in the order they were added. Remove a handler before its object is freed. TsgcGaugeDataLink uses them. |
| `RemoveUserChangeListener` | More handlers of the user changes, called after OnUserChange in the order they were added. Remove a handler before its object is freed. TsgcGaugeDataLink uses them. |
| `Wheel` | aDelta wheel notches, above 0 increases. |

## Method details

### KeyDown

Forward a key. True when the key was used, so the host marks it handled.

```pascal
function KeyDown(aKey: TsgcGaugeInputKey): Boolean;
```

```cpp
bool __fastcall KeyDown(TsgcGaugeInputKey aKey);
```

### KeyUp

Forward a key. True when the key was used, so the host marks it handled.

```pascal
function KeyUp(aKey: TsgcGaugeInputKey): Boolean;
```

```cpp
bool __fastcall KeyUp(TsgcGaugeInputKey aKey);
```

### PointerDown

A press at a point in device pixels of the last render. True when the press starts a drag or a press, so the host captures the pointer.

```pascal
function PointerDown(aX, aY: Double): Boolean;
```

```cpp
bool __fastcall PointerDown(double aX, double aY);
```

### PointerMove

Move and release of the pointer, in the same pixels.

```pascal
function PointerMove(aX, aY: Double): Boolean;
```

```cpp
bool __fastcall PointerMove(double aX, double aY);
```

### PointerUp

Move and release of the pointer, in the same pixels.

```pascal
function PointerUp(aX, aY: Double): Boolean;
```

```cpp
bool __fastcall PointerUp(double aX, double aY);
```

### PointerCancel

Ends a pointer drag and a press held with the keyboard, when the host loses the focus or the capture. A momentary button is released and fires OnUserChange; a latching button does not toggle.

```pascal
procedure PointerCancel;
```

```cpp
void __fastcall PointerCancel();
```

### AddUserChangeListener

More handlers of the user changes, called after OnUserChange in the order they were added. Remove a handler before its object is freed. TsgcGaugeDataLink uses them.

```pascal
procedure AddUserChangeListener(aListener: TNotifyEvent);
```

```cpp
void __fastcall AddUserChangeListener(TNotifyEvent aListener);
```

### RemoveUserChangeListener

More handlers of the user changes, called after OnUserChange in the order they were added. Remove a handler before its object is freed. TsgcGaugeDataLink uses them.

```pascal
procedure RemoveUserChangeListener(aListener: TNotifyEvent);
```

```cpp
void __fastcall RemoveUserChangeListener(TNotifyEvent aListener);
```

### Wheel

aDelta wheel notches, above 0 increases.

```pascal
function Wheel(aDelta: Integer): Boolean;
```

```cpp
bool __fastcall Wheel(int aDelta);
```

