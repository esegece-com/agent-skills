# TsgcWpfCurrencyEdit

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Wpf
host: Wpf
delphi: TsgcVCLCurrencyEdit, TsgcFMXCurrencyEdit (unit sgcEditors_VCL_Mask)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfCurrencyEdit x:Name="WpfCurrencyEdit1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `IsEmptyProperty` | `bool` | `TsgcWpfCustomCurrencyEdit` |
| `TextProperty` | `string` | `TsgcWpfCustomButtonEdit` |
| `ValueProperty` | `decimal` | `TsgcWpfCustomCurrencyEdit` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowEmpty { get; set; }` | `bool` |
| `bool AllowNegative { get; set; }` | `bool` |
| `TsgcButtonEditModel ButtonModel { get; }` | [TsgcButtonEditModel](../types/TsgcButtonEditModel.md) |
| `TsgcEditorButtons Buttons { get; set; }` | [TsgcEditorButtons](../types/TsgcEditorButtons.md) |
| `string CurrencyCode { get; set; }` | `string` |
| `TsgcCurrencyEditModel CurrencyModel { get; }` | [TsgcCurrencyEditModel](../types/TsgcCurrencyEditModel.md) |
| `string CurrencySymbol { get; set; }` | `string` |
| `int Decimals { get; set; }` | `int` |
| `bool DroppedDown { get; set; }` | `bool` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](../types/TsgcEditorFormatSettings.md) |
| `uint FrameCount { get; }` | `uint` |
| `TsgcWpfEditorInnerEdit InnerEdit { get; }` | `TsgcWpfEditorInnerEdit` |
| `Rect InnerEditRect { get; }` | `Rect` |
| `bool IsEmpty { get; }` | `bool` |
| `int MaxFPS { get; set; }` | `int` |
| `decimal MaxValue { get; set; }` | `decimal` |
| `decimal MinValue { get; set; }` | `decimal` |
| `TsgcEditorModel Model { get; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `int NegativePattern { get; set; }` | `int` |
| `TsgcEditorButtonClickEvent OnButtonClick { get; set; }` | [TsgcEditorButtonClickEvent](../types/TsgcEditorButtonClickEvent.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcEditorDrawButtonEvent OnDrawButton { get; set; }` | [TsgcEditorDrawButtonEvent](../types/TsgcEditorDrawButtonEvent.md) |
| `TsgcEditorCurrencyParseErrorEvent OnParseError { get; set; }` | [TsgcEditorCurrencyParseErrorEvent](../types/TsgcEditorCurrencyParseErrorEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWpfEditorPopup Popup { get; }` | `TsgcWpfEditorPopup` |
| `int PositivePattern { get; set; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcUISmartPasteFieldType SmartPasteFieldType { get; }` | [TsgcUISmartPasteFieldType](../types/TsgcUISmartPasteFieldType.md) |
| `TsgcEditorCurrencySymbolMode SymbolMode { get; set; }` | [TsgcEditorCurrencySymbolMode](../types/TsgcEditorCurrencySymbolMode.md) |
| `string Text { get; set; }` | `string` |
| `string TextHint { get; set; }` | `string` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `bool UseGrouping { get; set; }` | `bool` |
| `decimal Value { get; set; }` | `decimal` |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginInit()` | `void` |
| `void Clear()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void CloseUp(bool aAccept)` | `void` |
| `void ContentChanged()` | `void` |
| `void DropDown()` | `void` |
| `void EndInit()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `int LogicalHeight()` | `int` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `int LogicalWidth()` | `int` |
| `bool NumericGetRange(out string aMinValue, out string aMaxValue, out int aDecimals)` | `bool` |
| `bool NumericGetValue(out double aValue)` | `bool` |
| `bool NumericSetValue(double aValue)` | `bool` |
| `void OverlayChanged()` | `void` |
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

