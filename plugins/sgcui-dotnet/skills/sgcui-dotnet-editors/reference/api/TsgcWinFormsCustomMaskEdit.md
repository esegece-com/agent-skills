# TsgcWinFormsCustomMaskEdit

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.WinForms
host: WinForms

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `char BlankChar { get; set; }` | `char` |
| `TsgcButtonEditModel ButtonModel { get; }` | [TsgcButtonEditModel](../types/TsgcButtonEditModel.md) |
| `TsgcEditorButtons Buttons { get; set; }` | [TsgcEditorButtons](../types/TsgcEditorButtons.md) |
| `bool DroppedDown { get; set; }` | `bool` |
| `string EditMask { get; set; }` | `string` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](../types/TsgcEditorFormatSettings.md) |
| `uint FrameCount { get; }` | `uint` |
| `TsgcWinFormsEditorInnerEdit InnerEdit { get; }` | `TsgcWinFormsEditorInnerEdit` |
| `TsgcMaskEditModel MaskModel { get; }` | [TsgcMaskEditModel](../types/TsgcMaskEditModel.md) |
| `TsgcEditorMaskSyntax MaskSyntax { get; set; }` | [TsgcEditorMaskSyntax](../types/TsgcEditorMaskSyntax.md) |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcEditorModel Model { get; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `TsgcEditorButtonClickEvent OnButtonClick { get; set; }` | [TsgcEditorButtonClickEvent](../types/TsgcEditorButtonClickEvent.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcEditorDrawButtonEvent OnDrawButton { get; set; }` | [TsgcEditorDrawButtonEvent](../types/TsgcEditorDrawButtonEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWinFormsEditorPopup Popup { get; }` | `TsgcWinFormsEditorPopup` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool SaveLiterals { get; set; }` | `bool` |
| `string Text { get; set; }` | `string` |
| `string TextHint { get; set; }` | `string` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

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
| `string EditText()` | `string` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `bool IsComplete()` | `bool` |
| `bool IsEmpty()` | `bool` |
| `int LogicalHeight()` | `int` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `int LogicalWidth()` | `int` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(Stream aStream, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, double aScale)` | `void` |
| `bool ValidationCheck(out string aMessage)` | `bool` |
| `string ValidationGetValue()` | `string` |
| `void ValidationSetState(string aMessage, bool aRequired)` | `void` |

