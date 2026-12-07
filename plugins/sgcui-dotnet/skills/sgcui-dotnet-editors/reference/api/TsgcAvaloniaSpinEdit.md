# TsgcAvaloniaSpinEdit

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Avalonia
host: Avalonia
delphi: TsgcVCLSpinEdit, TsgcFMXSpinEdit (unit sgcEditors_VCL_Value)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaSpinEdit x:Name="AvaloniaSpinEdit1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `IsEmptyProperty` | `bool` | `TsgcAvaloniaSpinEdit` |
| `ValueProperty` | `double` | `TsgcAvaloniaSpinEdit` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowEmpty { get; set; }` | `bool` |
| `TsgcEditorSpinButtons Buttons { get; set; }` | [TsgcEditorSpinButtons](../types/TsgcEditorSpinButtons.md) |
| `int Decimals { get; set; }` | `int` |
| `string DisplayFormat { get; set; }` | `string` |
| `bool DroppedDown { get; set; }` | `bool` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](../types/TsgcEditorFormatSettings.md) |
| `uint FrameCount { get; }` | `uint` |
| `double Increment { get; set; }` | `double` |
| `TsgcAvaloniaEditorInnerEdit InnerEdit { get; }` | `TsgcAvaloniaEditorInnerEdit` |
| `bool IsEmpty { get; }` | `bool` |
| `double LargeIncrement { get; set; }` | `double` |
| `int MaxFPS { get; set; }` | `int` |
| `double MaxValue { get; set; }` | `double` |
| `double MinValue { get; set; }` | `double` |
| `TsgcEditorModel Model { get; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcSpinParseErrorEvent OnParseError { get; set; }` | [TsgcSpinParseErrorEvent](../types/TsgcSpinParseErrorEvent.md) |
| `TsgcSpinValidateEvent OnValidate { get; set; }` | [TsgcSpinValidateEvent](../types/TsgcSpinValidateEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcAvaloniaEditorPopup Popup { get; }` | `TsgcAvaloniaEditorPopup` |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcUISmartPasteFieldType SmartPasteFieldType { get; }` | [TsgcUISmartPasteFieldType](../types/TsgcUISmartPasteFieldType.md) |
| `TsgcSpinModel SpinModel { get; }` | [TsgcSpinModel](../types/TsgcSpinModel.md) |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `string Units { get; set; }` | `string` |
| `double Value { get; set; }` | `double` |
| `TsgcEditorSpinValueType ValueType { get; set; }` | [TsgcEditorSpinValueType](../types/TsgcEditorSpinValueType.md) |
| `bool Wrap { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void CloseUp(bool aAccept)` | `void` |
| `void ContentChanged()` | `void` |
| `void DropDown()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `bool HitTest(Point point)` | `bool` |
| `int LogicalHeight()` | `int` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `int LogicalWidth()` | `int` |
| `bool NumericGetRange(out string aMinValue, out string aMaxValue, out int aDecimals)` | `bool` |
| `bool NumericGetValue(out double aValue)` | `bool` |
| `bool NumericSetValue(double aValue)` | `bool` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(Stream aStream, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, double aScale)` | `void` |
| `void SmartPasteAllowedValues(IList<string> aList)` | `void` |
| `string SmartPasteGetValue()` | `string` |
| `bool SmartPasteSetValue(string aValue)` | `bool` |
| `bool ValidationCheck(out string aMessage)` | `bool` |
| `string ValidationGetValue()` | `string` |
| `void ValidationSetState(string aMessage, bool aRequired)` | `void` |

