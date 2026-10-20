# TsgcAvaloniaRangeSlider

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Avalonia
host: Avalonia
delphi: TsgcVCLRangeSlider, TsgcFMXRangeSlider (unit sgcEditors_VCL_Value)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaRangeSlider x:Name="AvaloniaRangeSlider1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `EndValueProperty` | `double` | `TsgcAvaloniaRangeSlider` |
| `ValueProperty` | `double` | `TsgcAvaloniaRangeSlider` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool DroppedDown { get; set; }` | `bool` |
| `double EndValue { get; set; }` | `double` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](../types/TsgcEditorFormatSettings.md) |
| `uint FrameCount { get; }` | `uint` |
| `TsgcAvaloniaEditorInnerEdit InnerEdit { get; }` | `TsgcAvaloniaEditorInnerEdit` |
| `string LabelFormat { get; set; }` | `string` |
| `double LargeStep { get; set; }` | `double` |
| `double Max { get; set; }` | `double` |
| `int MaxFPS { get; set; }` | `int` |
| `double Min { get; set; }` | `double` |
| `double MinRange { get; set; }` | `double` |
| `TsgcEditorModel Model { get; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnChangeComplete { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcSliderFormatLabelEvent OnFormatLabel { get; set; }` | [TsgcSliderFormatLabelEvent](../types/TsgcSliderFormatLabelEvent.md) |
| `TsgcEditorOrientation Orientation { get; set; }` | [TsgcEditorOrientation](../types/TsgcEditorOrientation.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcAvaloniaEditorPopup Popup { get; }` | `TsgcAvaloniaEditorPopup` |
| `bool RangeMode { get; set; }` | `bool` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool ShowLabels { get; set; }` | `bool` |
| `bool ShowValueTip { get; set; }` | `bool` |
| `TsgcSliderModel SliderModel { get; }` | [TsgcSliderModel](../types/TsgcSliderModel.md) |
| `double Step { get; set; }` | `double` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `double TickInterval { get; set; }` | `double` |
| `TsgcEditorTickPlacement TickPlacement { get; set; }` | [TsgcEditorTickPlacement](../types/TsgcEditorTickPlacement.md) |
| `double Value { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginInit()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void CloseUp(bool aAccept)` | `void` |
| `void ContentChanged()` | `void` |
| `void DropDown()` | `void` |
| `void EndInit()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `bool HitTest(Point point)` | `bool` |
| `int LogicalHeight()` | `int` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `int LogicalWidth()` | `int` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(Stream aStream, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, double aScale)` | `void` |
| `bool ValidationCheck(out string aMessage)` | `bool` |
| `string ValidationGetValue()` | `string` |
| `void ValidationSetState(string aMessage, bool aRequired)` | `void` |

