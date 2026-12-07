# TsgcKnobGauge

kind: class
unit: sgcGauges_Input

## Properties

| Delphi | Type |
| --- | --- |
| `StartAngle: Double` | `Double` |
| `SweepAngle: Double` | `Double` |
| `Detents: Integer` | `Integer` |
| `Step: Double` | `Double` |
| `LargeStep: Double` | `Double` |
| `Dragging: Boolean (read-only)` | `Boolean` |
| `RightToLeft: Boolean` | `Boolean` |
| `ReadOnly: Boolean` | `Boolean` |
| `Clock: TsgcGaugeClockFunc` | [TsgcGaugeClockFunc](./TsgcGaugeClockFunc.md) |
| `Owner: TPersistent` | `TPersistent` |
| `Designing: Boolean` | `Boolean` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` |
| `StaticStamp: Integer (read-only)` | `Integer` |
| `Scales: TsgcGaugeScales` | [TsgcGaugeScales](./TsgcGaugeScales.md) |
| `Pointers: TsgcGaugePointers` | [TsgcGaugePointers](./TsgcGaugePointers.md) |
| `Thresholds: TsgcGaugeThresholds` | [TsgcGaugeThresholds](./TsgcGaugeThresholds.md) |
| `Animation: TsgcGaugeAnimation` | [TsgcGaugeAnimation](./TsgcGaugeAnimation.md) |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `Title: string` | `string` |
| `TitleFont: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |
| `Units: string` | `string` |
| `ShowValue: Boolean` | `Boolean` |
| `ValueFormat: string` | `string` |
| `ValueFont: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |
| `BackgroundColor: TsgcUIColor` | `TsgcUIColor` |
| `FaceColor: TsgcUIColor` | `TsgcUIColor` |
| `Skin: string` | `string` |
| `SkinData: TsgcGaugeSkin` | [TsgcGaugeSkin](./TsgcGaugeSkin.md) |
| `Value: Double` | `Double` |

## Events

| Delphi | Type |
| --- | --- |
| `OnUserChange: TNotifyEvent` | `TNotifyEvent` |
| `OnChange: TsgcGaugeChangeEvent` | [TsgcGaugeChangeEvent](./TsgcGaugeChangeEvent.md) |
| `OnThreshold: TsgcGaugeThresholdEvent` | [TsgcGaugeThresholdEvent](./TsgcGaugeThresholdEvent.md) |
| `OnFormatValue: TsgcGaugeFormatValueEvent` | [TsgcGaugeFormatValueEvent](./TsgcGaugeFormatValueEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function ValueToAngle(const aValue: Double): Double;
function Minimum: Double;
function Maximum: Double;
function SmallChange: Double;
function LargeChange: Double;
function UserSetValue(aValue: Double; aAnimate: Boolean = True): Boolean;
function EntryDecimals: Integer;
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

