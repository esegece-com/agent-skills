# TsgcAvaloniaMemo

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Avalonia
host: Avalonia
delphi: TsgcVCLMemo, TsgcFMXMemo (unit sgcEditors_VCL_Memo)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaMemo x:Name="AvaloniaMemo1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `SpellCheckerProperty` | `TsgcUISpellChecker` | `TsgcAvaloniaCustomMemo` |
| `TextProperty` | `string` | `TsgcAvaloniaCustomMemo` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AutoHeight { get; set; }` | `bool` |
| `bool DroppedDown { get; set; }` | `bool` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](../types/TsgcEditorFormatSettings.md) |
| `uint FrameCount { get; }` | `uint` |
| `TsgcAvaloniaEditorInnerEdit InnerEdit { get; }` | `TsgcAvaloniaEditorInnerEdit` |
| `TsgcAvaloniaEditorInnerEdit InnerMemo { get; }` | `TsgcAvaloniaEditorInnerEdit` |
| `string[] Lines { get; set; }` | `string[]` |
| `int MaxFPS { get; set; }` | `int` |
| `int MaxLength { get; set; }` | `int` |
| `int MaxLines { get; set; }` | `int` |
| `TsgcMemoModel MemoModel { get; }` | [TsgcMemoModel](../types/TsgcMemoModel.md) |
| `int MinLines { get; set; }` | `int` |
| `TsgcEditorModel Model { get; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcAvaloniaEditorPopup Popup { get; }` | `TsgcAvaloniaEditorPopup` |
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

## Methods

| Method | Returns |
| --- | --- |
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

