# TsgcWpfTokenEdit

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Wpf
host: Wpf
delphi: TsgcVCLTokenEdit, TsgcFMXTokenEdit (unit sgcEditors_VCL_Token)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfTokenEdit x:Name="WpfTokenEdit1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowDuplicates { get; set; }` | `bool` |
| `TsgcEditorStrings AutoCompleteItems { get; set; }` | [TsgcEditorStrings](../types/TsgcEditorStrings.md) |
| `TsgcEditorMatchMode AutoCompleteMatch { get; set; }` | [TsgcEditorMatchMode](../types/TsgcEditorMatchMode.md) |
| `int AutoCompleteMaxItems { get; set; }` | `int` |
| `int AutoCompleteMinChars { get; set; }` | `int` |
| `bool CaseSensitive { get; set; }` | `bool` |
| `string Delimiters { get; set; }` | `string` |
| `bool DroppedDown { get; set; }` | `bool` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](../types/TsgcEditorFormatSettings.md) |
| `uint FrameCount { get; }` | `uint` |
| `TsgcWpfEditorInnerEdit InnerEdit { get; }` | `TsgcWpfEditorInnerEdit` |
| `Rect InnerEditRect { get; }` | `Rect` |
| `TsgcEditorInvalidTokens InvalidTokens { get; set; }` | [TsgcEditorInvalidTokens](../types/TsgcEditorInvalidTokens.md) |
| `int MaxFPS { get; set; }` | `int` |
| `int MaxTokens { get; set; }` | `int` |
| `TsgcEditorModel Model { get; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `TsgcTokenAutoCompleteEvent OnAutoComplete { get; set; }` | [TsgcTokenAutoCompleteEvent](../types/TsgcTokenAutoCompleteEvent.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcTokenEvent OnTokenAdded { get; set; }` | [TsgcTokenEvent](../types/TsgcTokenEvent.md) |
| `TsgcTokenEvent OnTokenRemoved { get; set; }` | [TsgcTokenEvent](../types/TsgcTokenEvent.md) |
| `TsgcTokenValidateEvent OnValidateToken { get; set; }` | [TsgcTokenValidateEvent](../types/TsgcTokenValidateEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWpfEditorPopup Popup { get; }` | `TsgcWpfEditorPopup` |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcUISmartPasteFieldType SmartPasteFieldType { get; }` | [TsgcUISmartPasteFieldType](../types/TsgcUISmartPasteFieldType.md) |
| `string TextHint { get; set; }` | `string` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcTokenModel TokenModel { get; }` | [TsgcTokenModel](../types/TsgcTokenModel.md) |
| `TsgcEditorStrings Tokens { get; set; }` | [TsgcEditorStrings](../types/TsgcEditorStrings.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool AddToken(string aText)` | `bool` |
| `void Clear()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void CloseUp(bool aAccept)` | `void` |
| `void ContentChanged()` | `void` |
| `void DropDown()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `int LogicalHeight()` | `int` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `int LogicalWidth()` | `int` |
| `void OverlayChanged()` | `void` |
| `bool RemoveToken(int aIndex)` | `bool` |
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

