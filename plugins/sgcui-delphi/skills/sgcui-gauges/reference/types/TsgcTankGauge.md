# TsgcTankGauge

kind: class
unit: sgcGauges_Tank

## Properties

| Delphi | Type |
| --- | --- |
| `Shape: TsgcGaugeTankShape` | [TsgcGaugeTankShape](./TsgcGaugeTankShape.md) |
| `LimitHH: TsgcGaugeTankLimit` | [TsgcGaugeTankLimit](./TsgcGaugeTankLimit.md) |
| `LimitH: TsgcGaugeTankLimit` | [TsgcGaugeTankLimit](./TsgcGaugeTankLimit.md) |
| `LimitL: TsgcGaugeTankLimit` | [TsgcGaugeTankLimit](./TsgcGaugeTankLimit.md) |
| `LimitLL: TsgcGaugeTankLimit` | [TsgcGaugeTankLimit](./TsgcGaugeTankLimit.md) |
| `LimitHysteresis: Double` | `Double` |
| `ValueText: TsgcGaugeTankValueText` | [TsgcGaugeTankValueText](./TsgcGaugeTankValueText.md) |
| `ShowScale: Boolean` | `Boolean` |
| `ShowLimitMarks: Boolean` | `Boolean` |
| `LiquidColor: TsgcUIColor` | `TsgcUIColor` |
| `ColorLiquidByLimit: Boolean` | `Boolean` |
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
| `OnChange: TsgcGaugeChangeEvent` | [TsgcGaugeChangeEvent](./TsgcGaugeChangeEvent.md) |
| `OnThreshold: TsgcGaugeThresholdEvent` | [TsgcGaugeThresholdEvent](./TsgcGaugeThresholdEvent.md) |
| `OnFormatValue: TsgcGaugeFormatValueEvent` | [TsgcGaugeFormatValueEvent](./TsgcGaugeFormatValueEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function LimitState: TsgcGaugeTankLimitState;
function LimitStateOf(const aValue: Double): TsgcGaugeTankLimitState;
function PercentOf(const aValue: Double): Double;
function GetLayout(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aScale: Double = 1): TsgcGaugeTankLayout;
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

