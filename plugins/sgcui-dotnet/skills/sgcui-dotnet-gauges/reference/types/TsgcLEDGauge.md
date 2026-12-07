# TsgcLEDGauge

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcGaugeAnimation Animation { get; set; }` | [TsgcGaugeAnimation](TsgcGaugeAnimation.md) |
| `uint BackgroundColor { get; set; }` | `uint` |
| `bool Blink { get; set; }` | `bool` |
| `int BlinkInterval { get; set; }` | `int` |
| `TsgcGaugeClockFunc Clock { get; set; }` | [TsgcGaugeClockFunc](TsgcGaugeClockFunc.md) |
| `bool Designing { get; set; }` | `bool` |
| `uint FaceColor { get; set; }` | `uint` |
| `TsgcGaugeFormatSettings FormatSettings { get; set; }` | [TsgcGaugeFormatSettings](TsgcGaugeFormatSettings.md) |
| `uint OffColor { get; set; }` | `uint` |
| `TsgcGaugeChangeEvent OnChange { get; set; }` | [TsgcGaugeChangeEvent](TsgcGaugeChangeEvent.md) |
| `uint OnColor { get; set; }` | `uint` |
| `TsgcGaugeFormatValueEvent OnFormatValue { get; set; }` | [TsgcGaugeFormatValueEvent](TsgcGaugeFormatValueEvent.md) |
| `TsgcGaugeThresholdEvent OnThreshold { get; set; }` | [TsgcGaugeThresholdEvent](TsgcGaugeThresholdEvent.md) |
| `object Owner { get; set; }` | `object` |
| `TsgcGaugePointers Pointers { get; set; }` | [TsgcGaugePointers](TsgcGaugePointers.md) |
| `TsgcGaugeScales Scales { get; set; }` | [TsgcGaugeScales](TsgcGaugeScales.md) |
| `TsgcGaugeLEDShape Shape { get; set; }` | [TsgcGaugeLEDShape](TsgcGaugeLEDShape.md) |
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
| `TsgcGaugeLEDLayout GetLayout(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | [TsgcGaugeLEDLayout](TsgcGaugeLEDLayout.md) |
| `bool IsAnimating(double aNowMs)` | `bool` |
| `bool IsLit(double aNowMs)` | `bool` |
| `double NextFrameMs(double aNowMs)` | `double` |
| `double NowMs()` | `double` |
| `TsgcGaugeScale PointerScale(int aPointer)` | [TsgcGaugeScale](TsgcGaugeScale.md) |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, double aNowMs)` | `void` |
| `void RenderDynamic(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, double aNowMs)` | `void` |
| `void RenderStatic(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SetValue(int aPointer, double aValue, bool aAnimate)` | `void` |
| `string ValueToText(int aPointer, double aValue)` | `string` |

