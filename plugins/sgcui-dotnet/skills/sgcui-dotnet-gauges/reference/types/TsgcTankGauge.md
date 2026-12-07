# TsgcTankGauge

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges

## Properties

| Property | Type |
| --- | --- |
| `TsgcGaugeAnimation Animation { get; set; }` | [TsgcGaugeAnimation](TsgcGaugeAnimation.md) |
| `uint BackgroundColor { get; set; }` | `uint` |
| `TsgcGaugeClockFunc Clock { get; set; }` | [TsgcGaugeClockFunc](TsgcGaugeClockFunc.md) |
| `bool ColorLiquidByLimit { get; set; }` | `bool` |
| `bool Designing { get; set; }` | `bool` |
| `uint FaceColor { get; set; }` | `uint` |
| `TsgcGaugeFormatSettings FormatSettings { get; set; }` | [TsgcGaugeFormatSettings](TsgcGaugeFormatSettings.md) |
| `TsgcGaugeTankLimit LimitH { get; set; }` | [TsgcGaugeTankLimit](TsgcGaugeTankLimit.md) |
| `TsgcGaugeTankLimit LimitHH { get; set; }` | [TsgcGaugeTankLimit](TsgcGaugeTankLimit.md) |
| `double LimitHysteresis { get; set; }` | `double` |
| `TsgcGaugeTankLimit LimitL { get; set; }` | [TsgcGaugeTankLimit](TsgcGaugeTankLimit.md) |
| `TsgcGaugeTankLimit LimitLL { get; set; }` | [TsgcGaugeTankLimit](TsgcGaugeTankLimit.md) |
| `uint LiquidColor { get; set; }` | `uint` |
| `TsgcGaugeChangeEvent OnChange { get; set; }` | [TsgcGaugeChangeEvent](TsgcGaugeChangeEvent.md) |
| `TsgcGaugeFormatValueEvent OnFormatValue { get; set; }` | [TsgcGaugeFormatValueEvent](TsgcGaugeFormatValueEvent.md) |
| `TsgcGaugeThresholdEvent OnThreshold { get; set; }` | [TsgcGaugeThresholdEvent](TsgcGaugeThresholdEvent.md) |
| `object Owner { get; set; }` | `object` |
| `TsgcGaugePointers Pointers { get; set; }` | [TsgcGaugePointers](TsgcGaugePointers.md) |
| `TsgcGaugeScales Scales { get; set; }` | [TsgcGaugeScales](TsgcGaugeScales.md) |
| `TsgcGaugeTankShape Shape { get; set; }` | [TsgcGaugeTankShape](TsgcGaugeTankShape.md) |
| `bool ShowLimitMarks { get; set; }` | `bool` |
| `bool ShowScale { get; set; }` | `bool` |
| `bool ShowValue { get; set; }` | `bool` |
| `string Skin { get; set; }` | `string` |
| `TsgcGaugeSkin SkinData { get; set; }` | [TsgcGaugeSkin](TsgcGaugeSkin.md) |
| `int StaticStamp { get; }` | `int` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcGaugeThresholds Thresholds { get; set; }` | [TsgcGaugeThresholds](TsgcGaugeThresholds.md) |
| `string Title { get; set; }` | `string` |
| `TsgcUITextStyle TitleFont { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `string Units { get; set; }` | `string` |
| `double Value { get; set; }` | `double` |
| `TsgcUITextStyle ValueFont { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `string ValueFormat { get; set; }` | `string` |
| `TsgcGaugeTankValueText ValueText { get; set; }` | [TsgcGaugeTankValueText](TsgcGaugeTankValueText.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int ActivePointerCount()` | `int` |
| `int ActiveScaleCount()` | `int` |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `double DisplayEndValue(int aPointer, double aNowMs)` | `double` |
| `double DisplayValue(int aPointer, double aNowMs)` | `double` |
| `void EndUpdate()` | `void` |
| `TsgcGaugeTankLayout GetLayout(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | [TsgcGaugeTankLayout](TsgcGaugeTankLayout.md) |
| `bool IsAnimating(double aNowMs)` | `bool` |
| `TsgcGaugeTankLimitState LimitState()` | [TsgcGaugeTankLimitState](TsgcGaugeTankLimitState.md) |
| `TsgcGaugeTankLimitState LimitStateOf(double aValue)` | [TsgcGaugeTankLimitState](TsgcGaugeTankLimitState.md) |
| `double NextFrameMs(double aNowMs)` | `double` |
| `double NowMs()` | `double` |
| `double PercentOf(double aValue)` | `double` |
| `TsgcGaugeScale PointerScale(int aPointer)` | [TsgcGaugeScale](TsgcGaugeScale.md) |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, double aNowMs)` | `void` |
| `void RenderDynamic(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, double aNowMs)` | `void` |
| `void RenderStatic(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SetValue(int aPointer, double aValue, bool aAnimate)` | `void` |
| `string ValueToText(int aPointer, double aValue)` | `string` |

