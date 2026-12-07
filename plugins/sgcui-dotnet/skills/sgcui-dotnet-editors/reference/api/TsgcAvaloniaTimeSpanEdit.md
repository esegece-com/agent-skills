# TsgcAvaloniaTimeSpanEdit

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Avalonia
host: Avalonia
delphi: TsgcVCLTimeSpanEdit, TsgcFMXTimeSpanEdit (unit sgcEditors_VCL_TimeSpan)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaTimeSpanEdit x:Name="AvaloniaTimeSpanEdit1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `DisplayFormatProperty` | `TsgcTimeSpanDisplayFormat` | `TsgcAvaloniaTimeSpanEdit` |
| `MaxValueProperty` | `TimeSpan` | `TsgcAvaloniaTimeSpanEdit` |
| `MinValueProperty` | `TimeSpan` | `TsgcAvaloniaTimeSpanEdit` |
| `ReadOnlyProperty` | `bool` | `TsgcAvaloniaTimeSpanEdit` |
| `SegmentsProperty` | `TsgcTimeSpanSegments` | `TsgcAvaloniaTimeSpanEdit` |
| `ValueProperty` | `TimeSpan` | `TsgcAvaloniaTimeSpanEdit` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowNegative { get; set; }` | `bool` |
| `TsgcTimeSpanDisplayFormat DisplayFormat { get; set; }` | [TsgcTimeSpanDisplayFormat](../types/TsgcTimeSpanDisplayFormat.md) |
| `uint FrameCount { get; }` | `uint` |
| `int Increment { get; set; }` | `int` |
| `int MaxFPS { get; set; }` | `int` |
| `TimeSpan MaxValue { get; set; }` | `TimeSpan` |
| `TimeSpan MinValue { get; set; }` | `TimeSpan` |
| `TsgcEditorsTimeSpan Model { get; }` | [TsgcEditorsTimeSpan](../types/TsgcEditorsTimeSpan.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcTimeSpanSegments Segments { get; set; }` | [TsgcTimeSpanSegments](../types/TsgcTimeSpanSegments.md) |
| `bool ShowButtons { get; set; }` | `bool` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TimeSpan Value { get; set; }` | `TimeSpan` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

