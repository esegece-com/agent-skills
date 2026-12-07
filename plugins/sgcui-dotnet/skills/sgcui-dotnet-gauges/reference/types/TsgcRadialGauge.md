# TsgcRadialGauge

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges

## Properties

| Property | Type |
| --- | --- |
| `TsgcGaugeAnimation Animation { get; set; }` | [TsgcGaugeAnimation](TsgcGaugeAnimation.md) |
| `uint BackgroundColor { get; set; }` | `uint` |
| `TsgcGaugeBezelStyle BezelStyle { get; set; }` | [TsgcGaugeBezelStyle](TsgcGaugeBezelStyle.md) |
| `TsgcGaugeClockFunc Clock { get; set; }` | [TsgcGaugeClockFunc](TsgcGaugeClockFunc.md) |
| `bool Designing { get; set; }` | `bool` |
| `uint FaceColor { get; set; }` | `uint` |
| `TsgcGaugeFormatSettings FormatSettings { get; set; }` | [TsgcGaugeFormatSettings](TsgcGaugeFormatSettings.md) |
| `TsgcGaugeChangeEvent OnChange { get; set; }` | [TsgcGaugeChangeEvent](TsgcGaugeChangeEvent.md) |
| `TsgcGaugeFormatValueEvent OnFormatValue { get; set; }` | [TsgcGaugeFormatValueEvent](TsgcGaugeFormatValueEvent.md) |
| `TsgcGaugeThresholdEvent OnThreshold { get; set; }` | [TsgcGaugeThresholdEvent](TsgcGaugeThresholdEvent.md) |
| `object Owner { get; set; }` | `object` |
| `TsgcGaugePointers Pointers { get; set; }` | [TsgcGaugePointers](TsgcGaugePointers.md) |
| `TsgcGaugeRadialStyle RadialStyle { get; set; }` | [TsgcGaugeRadialStyle](TsgcGaugeRadialStyle.md) |
| `TsgcGaugeScales Scales { get; set; }` | [TsgcGaugeScales](TsgcGaugeScales.md) |
| `bool ShowValue { get; set; }` | `bool` |
| `string Skin { get; set; }` | `string` |
| `TsgcGaugeSkin SkinData { get; set; }` | [TsgcGaugeSkin](TsgcGaugeSkin.md) |
| `double StartAngle { get; set; }` | `double` |
| `int StaticStamp { get; }` | `int` |
| `double SweepAngle { get; set; }` | `double` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcGaugeThresholds Thresholds { get; set; }` | [TsgcGaugeThresholds](TsgcGaugeThresholds.md) |
| `string Title { get; set; }` | `string` |
| `TsgcUITextStyle TitleFont { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `string Units { get; set; }` | `string` |
| `double Value { get; set; }` | `double` |
| `TsgcUITextStyle ValueFont { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `string ValueFormat { get; set; }` | `string` |
| `TsgcGaugeValuePosition ValuePosition { get; set; }` | [TsgcGaugeValuePosition](TsgcGaugeValuePosition.md) |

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
| `void GetArc(out double aStart, out double aSweep)` | `void` |
| `TsgcGaugeRadialLayout GetLayout(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | [TsgcGaugeRadialLayout](TsgcGaugeRadialLayout.md) |
| `bool IsAnimating(double aNowMs)` | `bool` |
| `double NextFrameMs(double aNowMs)` | `double` |
| `double NowMs()` | `double` |
| `TsgcGaugeScale PointerScale(int aPointer)` | [TsgcGaugeScale](TsgcGaugeScale.md) |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, double aNowMs)` | `void` |
| `void RenderDynamic(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, double aNowMs)` | `void` |
| `void RenderStatic(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `TsgcGaugeScaleGeometry ScaleGeometry(TsgcGaugeRadialLayout aLayout, int aScaleIndex)` | [TsgcGaugeScaleGeometry](TsgcGaugeScaleGeometry.md) |
| `void SetValue(int aPointer, double aValue, bool aAnimate)` | `void` |
| `double ValueToAngle(int aScaleIndex, double aValue)` | `double` |
| `string ValueToText(int aPointer, double aValue)` | `string` |

