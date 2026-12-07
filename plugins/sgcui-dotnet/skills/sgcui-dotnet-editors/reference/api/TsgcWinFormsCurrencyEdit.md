# TsgcWinFormsCurrencyEdit

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.WinForms
host: WinForms
delphi: TsgcVCLCurrencyEdit, TsgcFMXCurrencyEdit (unit sgcEditors_VCL_Mask)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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
| `string DataField { get; set; }` | `string` |
| `string DataMember { get; set; }` | `string` |
| `object DataSource { get; set; }` | `object` |
| `int Decimals { get; set; }` | `int` |
| `bool DroppedDown { get; set; }` | `bool` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](../types/TsgcEditorFormatSettings.md) |
| `uint FrameCount { get; }` | `uint` |
| `TsgcWinFormsEditorInnerEdit InnerEdit { get; }` | `TsgcWinFormsEditorInnerEdit` |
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
| `TsgcWinFormsEditorPopup Popup { get; }` | `TsgcWinFormsEditorPopup` |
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

## Events

| Event | Handler |
| --- | --- |
| `PropertyChanged` | `PropertyChangedEventHandler` |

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
| `int LogicalHeight()` | `int` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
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

