# TsgcPushButtonGauge

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges

## Properties

| Property | Type |
| --- | --- |
| `TsgcGaugeAnimation Animation { get; set; }` | [TsgcGaugeAnimation](TsgcGaugeAnimation.md) |
| `uint BackgroundColor { get; set; }` | `uint` |
| `bool Checked { get; set; }` | `bool` |
| `TsgcGaugeClockFunc Clock { get; set; }` | [TsgcGaugeClockFunc](TsgcGaugeClockFunc.md) |
| `bool Designing { get; set; }` | `bool` |
| `bool Dragging { get; }` | `bool` |
| `uint FaceColor { get; set; }` | `uint` |
| `TsgcGaugeFormatSettings FormatSettings { get; set; }` | [TsgcGaugeFormatSettings](TsgcGaugeFormatSettings.md) |
| `uint LEDColor { get; set; }` | `uint` |
| `TsgcGaugeButtonMode Mode { get; set; }` | [TsgcGaugeButtonMode](TsgcGaugeButtonMode.md) |
| `TsgcGaugeChangeEvent OnChange { get; set; }` | [TsgcGaugeChangeEvent](TsgcGaugeChangeEvent.md) |
| `TsgcGaugeFormatValueEvent OnFormatValue { get; set; }` | [TsgcGaugeFormatValueEvent](TsgcGaugeFormatValueEvent.md) |
| `TsgcGaugeThresholdEvent OnThreshold { get; set; }` | [TsgcGaugeThresholdEvent](TsgcGaugeThresholdEvent.md) |
| `TsgcUINotifyEvent OnUserChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object Owner { get; set; }` | `object` |
| `TsgcGaugePointers Pointers { get; set; }` | [TsgcGaugePointers](TsgcGaugePointers.md) |
| `bool Pressed { get; }` | `bool` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool RightToLeft { get; set; }` | `bool` |
| `TsgcGaugeScales Scales { get; set; }` | [TsgcGaugeScales](TsgcGaugeScales.md) |
| `bool ShowLED { get; set; }` | `bool` |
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
| `void AddUserChangeListener(TsgcUINotifyEvent aListener)` | `void` |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `bool Click()` | `bool` |
| `double DisplayEndValue(int aPointer, double aNowMs)` | `double` |
| `double DisplayValue(int aPointer, double aNowMs)` | `double` |
| `void EndUpdate()` | `void` |
| `bool IsAnimating(double aNowMs)` | `bool` |
| `bool KeyDown(TsgcGaugeInputKey aKey)` | `bool` |
| `bool KeyUp(TsgcGaugeInputKey aKey)` | `bool` |
| `double NextFrameMs(double aNowMs)` | `double` |
| `double NowMs()` | `double` |
| `void PointerCancel()` | `void` |
| `bool PointerDown(double aX, double aY)` | `bool` |
| `bool PointerMove(double aX, double aY)` | `bool` |
| `TsgcGaugeScale PointerScale(int aPointer)` | [TsgcGaugeScale](TsgcGaugeScale.md) |
| `bool PointerUp(double aX, double aY)` | `bool` |
| `void RemoveUserChangeListener(TsgcUINotifyEvent aListener)` | `void` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, double aNowMs)` | `void` |
| `void RenderDynamic(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, double aNowMs)` | `void` |
| `void RenderStatic(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SetValue(int aPointer, double aValue, bool aAnimate)` | `void` |
| `string ValueToText(int aPointer, double aValue)` | `string` |
| `bool Wheel(int aDelta)` | `bool` |

