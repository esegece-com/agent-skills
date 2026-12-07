# TsgcCustomGauge

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges

## Overview

**Unit:** sgcGauges_Model

The base class of the sixteen gauge models (twelve displays and the four input gauges), a TPersistent without a window. A host control creates the model of its type and returns it in its Gauge property; a program without a user interface creates the model itself, such as TsgcRadialGauge.Create, and frees it. A new model has one scale from 0 to 100 and one pointer.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcGaugeAnimation Animation { get; set; }` | [TsgcGaugeAnimation](TsgcGaugeAnimation.md) | Enabled (default True), Duration in milliseconds (default 300) and Easing (default geCubicOut). |
| `uint BackgroundColor { get; set; }` | `uint` | The colour behind the gauge and the colour of the face. 0 uses the theme. |
| `TsgcGaugeClockFunc Clock { get; set; }` | [TsgcGaugeClockFunc](TsgcGaugeClockFunc.md) | Public. A function that returns the time in milliseconds for the animation. nil uses the system clock. |
| `bool Designing { get; set; }` | `bool` | Public. Set by the hosts at design time, where nothing animates. |
| `uint FaceColor { get; set; }` | `uint` | The colour behind the gauge and the colour of the face. 0 uses the theme. |
| `TsgcGaugeFormatSettings FormatSettings { get; set; }` | [TsgcGaugeFormatSettings](TsgcGaugeFormatSettings.md) | Public. The settings of the value text and the labels, with '.' as the decimal separator by default. |
| `TsgcGaugeChangeEvent OnChange { get; set; }` | [TsgcGaugeChangeEvent](TsgcGaugeChangeEvent.md) | A change: gckStatic for the static layer, gckDynamic for a value or a pointer move. Called in the thread of the change. |
| `TsgcGaugeFormatValueEvent OnFormatValue { get; set; }` | [TsgcGaugeFormatValueEvent](TsgcGaugeFormatValueEvent.md) | Replaces the value text. |
| `TsgcGaugeThresholdEvent OnThreshold { get; set; }` | [TsgcGaugeThresholdEvent](TsgcGaugeThresholdEvent.md) | A pointer crossed a threshold. On a model it is called in the thread that wrote the value; the controls call it in the main thread. |
| `object Owner { get; set; }` | `object` | Public. The host control, or nil for a headless model. |
| `TsgcGaugePointers Pointers { get; set; }` | [TsgcGaugePointers](TsgcGaugePointers.md) | The pointers. See TsgcGaugePointer. Community uses only the first one. |
| `TsgcGaugeScales Scales { get; set; }` | [TsgcGaugeScales](TsgcGaugeScales.md) | The scales. See TsgcGaugeScale. Community uses only the first one. |
| `bool ShowValue { get; set; }` | `bool` | Draws the value text. Default True. |
| `string Skin { get; set; }` | `string` | The name of a registered skin. Empty (the default) uses the default skin of the application, see Skins. |
| `TsgcGaugeSkin SkinData { get; set; }` | [TsgcGaugeSkin](TsgcGaugeSkin.md) | The skin settings of this gauge, applied over the named skin. A change is a static change. Assign copies Skin and SkinData. StaticStamp includes sgcGaugesSkinStamp, so a registry or default skin change redraws the static layer. |
| `int StaticStamp { get; }` | `int` | Public, read only. Incremented by every static change; a host compares it to know whether its cached static layer is current. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | utDefault (default, follows the application theme), utLight or utDark. |
| `TsgcGaugeThresholds Thresholds { get; set; }` | [TsgcGaugeThresholds](TsgcGaugeThresholds.md) | The thresholds. See TsgcGaugeThreshold. |
| `string Title { get; set; }` | `string` | The caption of the gauge and its font. |
| `TsgcUITextStyle TitleFont { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) | The caption of the gauge and its font. |
| `string Units { get; set; }` | `string` | The text drawn next to the value text. ValueToText does not append it. |
| `double Value { get; set; }` | `double` | The value of pointer 0, the same as SetValue(0, Value). |
| `TsgcUITextStyle ValueFont { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) | The font of the value text. A Color of 0 follows the theme. |
| `string ValueFormat { get; set; }` | `string` | The FormatFloat mask of the value text. Empty uses the decimals of the major step of the scale. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int ActivePointerCount()` | `int` | The scales and pointers the edition draws, and the scale of a pointer. |
| `int ActiveScaleCount()` | `int` | The scales and pointers the edition draws, and the scale of a pointer. |
| `void Assign(object Source)` | `void` | |
| `void BeginUpdate()` | `void` | Collect the changes between them into one OnChange. |
| `double DisplayEndValue(int aPointer, double aNowMs)` | `double` | |
| `double DisplayValue(int aPointer, double aNowMs)` | `double` | The drawn value of a pointer at a time of the Clock, during an animation. |
| `void EndUpdate()` | `void` | Collect the changes between them into one OnChange. |
| `bool IsAnimating(double aNowMs)` | `bool` | Whether a pointer moves, and when the next timed frame (a blink, a clock tick) is due. |
| `double NextFrameMs(double aNowMs)` | `double` | Whether a pointer moves, and when the next timed frame (a blink, a clock tick) is due. |
| `double NowMs()` | `double` | |
| `TsgcGaugeScale PointerScale(int aPointer)` | [TsgcGaugeScale](TsgcGaugeScale.md) | The scales and pointers the edition draws, and the scale of a pointer. |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, double aNowMs)` | `void` | Draw both layers, or one, on a TsgcUICanvas of aWidth x aHeight logical pixels at aScale. |
| `void RenderDynamic(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, double aNowMs)` | `void` | Draw both layers, or one, on a TsgcUICanvas of aWidth x aHeight logical pixels at aScale. |
| `void RenderStatic(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` | Draw both layers, or one, on a TsgcUICanvas of aWidth x aHeight logical pixels at aScale. |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | Save the gauge to a stream or a file at aWidth x aHeight logical pixels, at aScale. |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` | Save the gauge to a stream or a file at aWidth x aHeight logical pixels, at aScale. |
| `void SetValue(int aPointer, double aValue, bool aAnimate)` | `void` | Writes the value of a pointer, with an animation when aAnimate and Animation.Enabled are True. Thread safe. |
| `string ValueToText(int aPointer, double aValue)` | `string` | The value text of a value, with ValueFormat and OnFormatValue. |

