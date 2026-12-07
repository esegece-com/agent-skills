# TsgcWinFormsMemo

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.WinForms
host: WinForms
delphi: TsgcVCLMemo, TsgcFMXMemo (unit sgcEditors_VCL_Memo)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AutoHeight { get; set; }` | `bool` |
| `string DataField { get; set; }` | `string` |
| `string DataMember { get; set; }` | `string` |
| `object DataSource { get; set; }` | `object` |
| `bool DroppedDown { get; set; }` | `bool` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](../types/TsgcEditorFormatSettings.md) |
| `uint FrameCount { get; }` | `uint` |
| `TsgcWinFormsEditorInnerEdit InnerEdit { get; }` | `TsgcWinFormsEditorInnerEdit` |
| `TsgcWinFormsEditorInnerMemo InnerMemo { get; }` | `TsgcWinFormsEditorInnerMemo` |
| `string[] Lines { get; set; }` | `string[]` |
| `int MaxFPS { get; set; }` | `int` |
| `int MaxLength { get; set; }` | `int` |
| `int MaxLines { get; set; }` | `int` |
| `TsgcMemoModel MemoModel { get; }` | [TsgcMemoModel](../types/TsgcMemoModel.md) |
| `int MinLines { get; set; }` | `int` |
| `TsgcEditorModel Model { get; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWinFormsEditorPopup Popup { get; }` | `TsgcWinFormsEditorPopup` |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcEditorMemoScrollBars ScrollBars { get; set; }` | [TsgcEditorMemoScrollBars](../types/TsgcEditorMemoScrollBars.md) |
| `bool ShowCounter { get; set; }` | `bool` |
| `TsgcUISmartPasteFieldType SmartPasteFieldType { get; }` | [TsgcUISmartPasteFieldType](../types/TsgcUISmartPasteFieldType.md) |
| `TsgcUISpellChecker SpellChecker { get; set; }` | [TsgcUISpellChecker](../types/TsgcUISpellChecker.md) |
| `string Text { get; set; }` | `string` |
| `string TextHint { get; set; }` | `string` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `bool WantReturns { get; set; }` | `bool` |
| `bool WantTabs { get; set; }` | `bool` |
| `bool WordWrap { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `PropertyChanged` | `PropertyChangedEventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void CloseUp(bool aAccept)` | `void` |
| `void ContentChanged()` | `void` |
| `void DropDown()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `int LogicalHeight()` | `int` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `int LogicalWidth()` | `int` |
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

