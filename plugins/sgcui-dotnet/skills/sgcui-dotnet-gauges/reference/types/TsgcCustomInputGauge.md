# TsgcCustomInputGauge

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges

## Overview

**Unit:** sgcGauges_Input (.NET: namespace esegece.sgcGauges)

The base class of the four input gauge models, a TsgcCustomGauge that takes keys, pointer input and the wheel. It is framework neutral: the hosts forward the keyboard as TsgcGaugeInputKey, the pointer in device pixels of the last render and the wheel in notches, and the model changes its value. TsgcCustomRangeInputGauge (knob, slider) and TsgcCustomCheckInputGauge (toggle switch, push button) descend from it. The input controls return their model as TsgcCustomInputGauge in their Input property. In every edition. See Input gauges.

### Types

- **TsgcGaugeInputKey**: gikLeft, gikRight, gikUp, gikDown, gikPageUp, gikPageDown, gikHome, gikEnd, gikSpace, gikEnter.
- **TsgcGaugeButtonMode**: gbmMomentary (Checked while pressed), gbmLatching (each press toggles).

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcGaugeAnimation Animation { get; set; }` | [TsgcGaugeAnimation](TsgcGaugeAnimation.md) | |
| `uint BackgroundColor { get; set; }` | `uint` | |
| `TsgcGaugeClockFunc Clock { get; set; }` | [TsgcGaugeClockFunc](TsgcGaugeClockFunc.md) | |
| `bool Designing { get; set; }` | `bool` | |
| `bool Dragging { get; }` | `bool` | Public, read only. True while a pointer press is active. |
| `uint FaceColor { get; set; }` | `uint` | |
| `TsgcGaugeFormatSettings FormatSettings { get; set; }` | [TsgcGaugeFormatSettings](TsgcGaugeFormatSettings.md) | |
| `TsgcGaugeChangeEvent OnChange { get; set; }` | [TsgcGaugeChangeEvent](TsgcGaugeChangeEvent.md) | |
| `TsgcGaugeFormatValueEvent OnFormatValue { get; set; }` | [TsgcGaugeFormatValueEvent](TsgcGaugeFormatValueEvent.md) | |
| `TsgcGaugeThresholdEvent OnThreshold { get; set; }` | [TsgcGaugeThresholdEvent](TsgcGaugeThresholdEvent.md) | |
| `TsgcUINotifyEvent OnUserChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | Public. A change made by the user: keyboard, pointer, wheel or accessibility. A write of Value or Checked from code never fires it. The controls own this event and publish it as OnChange. On .NET it is a delegate property of type TsgcUINotifyEvent. |
| `object Owner { get; set; }` | `object` | |
| `TsgcGaugePointers Pointers { get; set; }` | [TsgcGaugePointers](TsgcGaugePointers.md) | |
| `bool ReadOnly { get; set; }` | `bool` | Published. Ignores the user input, not the code. Setting it True cancels a drag. Default False. |
| `bool RightToLeft { get; set; }` | `bool` | Public. Set by the host from its direction. Mirrors a horizontal slider, the switch and the LED of the button. The knob ignores it. |
| `TsgcGaugeScales Scales { get; set; }` | [TsgcGaugeScales](TsgcGaugeScales.md) | |
| `bool ShowValue { get; set; }` | `bool` | |
| `string Skin { get; set; }` | `string` | |
| `TsgcGaugeSkin SkinData { get; set; }` | [TsgcGaugeSkin](TsgcGaugeSkin.md) | |
| `int StaticStamp { get; }` | `int` | |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | |
| `TsgcGaugeThresholds Thresholds { get; set; }` | [TsgcGaugeThresholds](TsgcGaugeThresholds.md) | |
| `string Title { get; set; }` | `string` | |
| `TsgcUITextStyle TitleFont { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) | |
| `string Units { get; set; }` | `string` | |
| `double Value { get; set; }` | `double` | |
| `TsgcUITextStyle ValueFont { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) | |
| `string ValueFormat { get; set; }` | `string` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int ActivePointerCount()` | `int` | |
| `int ActiveScaleCount()` | `int` | |
| `void AddUserChangeListener(TsgcUINotifyEvent aListener)` | `void` | More handlers of the user changes, called after OnUserChange in the order they were added. Remove a handler before its object is freed. TsgcGaugeDataLink uses them. |
| `void Assign(object Source)` | `void` | |
| `void BeginUpdate()` | `void` | |
| `double DisplayEndValue(int aPointer, double aNowMs)` | `double` | |
| `double DisplayValue(int aPointer, double aNowMs)` | `double` | |
| `void EndUpdate()` | `void` | |
| `bool IsAnimating(double aNowMs)` | `bool` | |
| `bool KeyDown(TsgcGaugeInputKey aKey)` | `bool` | Forward a key. True when the key was used, so the host marks it handled. |
| `bool KeyUp(TsgcGaugeInputKey aKey)` | `bool` | Forward a key. True when the key was used, so the host marks it handled. |
| `double NextFrameMs(double aNowMs)` | `double` | |
| `double NowMs()` | `double` | |
| `void PointerCancel()` | `void` | Ends a pointer drag and a press held with the keyboard, when the host loses the focus or the capture. A momentary button is released and fires OnUserChange; a latching button does not toggle. |
| `bool PointerDown(double aX, double aY)` | `bool` | A press at a point in device pixels of the last render. True when the press starts a drag or a press, so the host captures the pointer. |
| `bool PointerMove(double aX, double aY)` | `bool` | Move and release of the pointer, in the same pixels. |
| `TsgcGaugeScale PointerScale(int aPointer)` | [TsgcGaugeScale](TsgcGaugeScale.md) | |
| `bool PointerUp(double aX, double aY)` | `bool` | Move and release of the pointer, in the same pixels. |
| `void RemoveUserChangeListener(TsgcUINotifyEvent aListener)` | `void` | More handlers of the user changes, called after OnUserChange in the order they were added. Remove a handler before its object is freed. TsgcGaugeDataLink uses them. |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, double aNowMs)` | `void` | |
| `void RenderDynamic(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, double aNowMs)` | `void` | |
| `void RenderStatic(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` | |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` | |
| `void SetValue(int aPointer, double aValue, bool aAnimate)` | `void` | |
| `string ValueToText(int aPointer, double aValue)` | `string` | |
| `bool Wheel(int aDelta)` | `bool` | aDelta wheel notches, above 0 increases. |

