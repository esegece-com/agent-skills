# TsgcDigitalGauge

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges

## Properties

| Property | Type |
| --- | --- |
| `TsgcUITextHAlign Alignment { get; set; }` | [TsgcUITextHAlign](TsgcUITextHAlign.md) |
| `TsgcGaugeAnimation Animation { get; set; }` | [TsgcGaugeAnimation](TsgcGaugeAnimation.md) |
| `uint BackgroundColor { get; set; }` | `uint` |
| `TsgcGaugeClockFunc Clock { get; set; }` | [TsgcGaugeClockFunc](TsgcGaugeClockFunc.md) |
| `bool Designing { get; set; }` | `bool` |
| `int Digits { get; set; }` | `int` |
| `TsgcGaugeDisplayType DisplayType { get; set; }` | [TsgcGaugeDisplayType](TsgcGaugeDisplayType.md) |
| `uint FaceColor { get; set; }` | `uint` |
| `TsgcGaugeFormatSettings FormatSettings { get; set; }` | [TsgcGaugeFormatSettings](TsgcGaugeFormatSettings.md) |
| `uint GhostColor { get; set; }` | `uint` |
| `TsgcGaugeChangeEvent OnChange { get; set; }` | [TsgcGaugeChangeEvent](TsgcGaugeChangeEvent.md) |
| `TsgcGaugeFormatValueEvent OnFormatValue { get; set; }` | [TsgcGaugeFormatValueEvent](TsgcGaugeFormatValueEvent.md) |
| `TsgcGaugeThresholdEvent OnThreshold { get; set; }` | [TsgcGaugeThresholdEvent](TsgcGaugeThresholdEvent.md) |
| `object Owner { get; set; }` | `object` |
| `TsgcGaugePointers Pointers { get; set; }` | [TsgcGaugePointers](TsgcGaugePointers.md) |
| `TsgcGaugeScales Scales { get; set; }` | [TsgcGaugeScales](TsgcGaugeScales.md) |
| `uint SegmentColor { get; set; }` | `uint` |
| `bool ShowGhost { get; set; }` | `bool` |
| `bool ShowValue { get; set; }` | `bool` |
| `double Skew { get; set; }` | `double` |
| `string Skin { get; set; }` | `string` |
| `TsgcGaugeSkin SkinData { get; set; }` | [TsgcGaugeSkin](TsgcGaugeSkin.md) |
| `int StaticStamp { get; }` | `int` |
| `string Text { get; set; }` | `string` |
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
| `string DisplayText(double aNowMs)` | `string` |
| `double DisplayValue(int aPointer, double aNowMs)` | `double` |
| `TsgcGaugeDisplayType EffectiveDisplayType()` | [TsgcGaugeDisplayType](TsgcGaugeDisplayType.md) |
| `void EndUpdate()` | `void` |
| `TsgcGaugeDigitalCell[] GetCells(double aNowMs)` | [TsgcGaugeDigitalCell[]](TsgcGaugeDigitalCell.md) |
| `TsgcGaugeDigitalLayout GetLayout(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | [TsgcGaugeDigitalLayout](TsgcGaugeDigitalLayout.md) |
| `TsgcGaugeDigitalCell[] GetSlots()` | [TsgcGaugeDigitalCell[]](TsgcGaugeDigitalCell.md) |
| `bool IsAnimating(double aNowMs)` | `bool` |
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

