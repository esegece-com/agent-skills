# TsgcAnnunciatorGauge

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges

## Properties

| Property | Type |
| --- | --- |
| `uint AdvisoryColor { get; set; }` | `uint` |
| `uint AlarmColor { get; set; }` | `uint` |
| `TsgcGaugeAnimation Animation { get; set; }` | [TsgcGaugeAnimation](TsgcGaugeAnimation.md) |
| `uint BackgroundColor { get; set; }` | `uint` |
| `TsgcGaugeClockFunc Clock { get; set; }` | [TsgcGaugeClockFunc](TsgcGaugeClockFunc.md) |
| `int Columns { get; set; }` | `int` |
| `bool Designing { get; set; }` | `bool` |
| `uint FaceColor { get; set; }` | `uint` |
| `int FlashInterval { get; set; }` | `int` |
| `TsgcGaugeFormatSettings FormatSettings { get; set; }` | [TsgcGaugeFormatSettings](TsgcGaugeFormatSettings.md) |
| `uint NormalColor { get; set; }` | `uint` |
| `TsgcGaugeChangeEvent OnChange { get; set; }` | [TsgcGaugeChangeEvent](TsgcGaugeChangeEvent.md) |
| `TsgcGaugeFormatValueEvent OnFormatValue { get; set; }` | [TsgcGaugeFormatValueEvent](TsgcGaugeFormatValueEvent.md) |
| `TsgcGaugeThresholdEvent OnThreshold { get; set; }` | [TsgcGaugeThresholdEvent](TsgcGaugeThresholdEvent.md) |
| `object Owner { get; set; }` | `object` |
| `TsgcGaugePointers Pointers { get; set; }` | [TsgcGaugePointers](TsgcGaugePointers.md) |
| `TsgcGaugeScales Scales { get; set; }` | [TsgcGaugeScales](TsgcGaugeScales.md) |
| `bool ShowValue { get; set; }` | `bool` |
| `string Skin { get; set; }` | `string` |
| `TsgcGaugeSkin SkinData { get; set; }` | [TsgcGaugeSkin](TsgcGaugeSkin.md) |
| `int StaticStamp { get; }` | `int` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcGaugeThresholds Thresholds { get; set; }` | [TsgcGaugeThresholds](TsgcGaugeThresholds.md) |
| `TsgcGaugeAnnunciatorTiles Tiles { get; set; }` | [TsgcGaugeAnnunciatorTiles](TsgcGaugeAnnunciatorTiles.md) |
| `string Title { get; set; }` | `string` |
| `TsgcUITextStyle TitleFont { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `string Units { get; set; }` | `string` |
| `double Value { get; set; }` | `double` |
| `TsgcUITextStyle ValueFont { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `string ValueFormat { get; set; }` | `string` |
| `uint WarningColor { get; set; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `void Acknowledge(int aIndex)` | `void` |
| `void AcknowledgeAll()` | `void` |
| `int ActivePointerCount()` | `int` |
| `int ActiveScaleCount()` | `int` |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `double DisplayEndValue(int aPointer, double aNowMs)` | `double` |
| `double DisplayValue(int aPointer, double aNowMs)` | `double` |
| `void EndUpdate()` | `void` |
| `bool FlashLit(double aNowMs)` | `bool` |
| `TsgcGaugeAnnunciatorLayout GetLayout(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale)` | [TsgcGaugeAnnunciatorLayout](TsgcGaugeAnnunciatorLayout.md) |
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
| `uint StateColor(TsgcGaugeAnnunciatorState aState)` | `uint` |
| `int TileAt(TsgcGaugeAnnunciatorLayout aLayout, double aX, double aY)` | `int` |
| `int TileAt(double aX, double aY)` | `int` |
| `TsgcUIRect TileRect(TsgcGaugeAnnunciatorLayout aLayout, int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `string ValueToText(int aPointer, double aValue)` | `string` |

