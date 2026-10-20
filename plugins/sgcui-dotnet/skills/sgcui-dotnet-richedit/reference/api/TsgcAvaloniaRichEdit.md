# TsgcAvaloniaRichEdit

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit.Avalonia
host: Avalonia
delphi: TsgcVCLRichEdit, TsgcFMXRichEdit (unit sgcRichEdit_VCL)

Add `using esegece.sgcRichEdit;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaRichEdit x:Name="AvaloniaRichEdit1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `DocumentFormatProperty` | `TsgcRichEditFormat` | `TsgcAvaloniaRichEdit` |
| `DocumentTextProperty` | `string` | `TsgcAvaloniaRichEdit` |

## Properties

| Property | Type |
| --- | --- |
| `string AsHTML { get; set; }` | `string` |
| `string AsJSON { get; set; }` | `string` |
| `string AsMarkdown { get; set; }` | `string` |
| `string AsRTF { get; set; }` | `string` |
| `string AsText { get; set; }` | `string` |
| `bool CaretBlinkOn { get; }` | `bool` |
| `uint Color { get; set; }` | `uint` |
| `TsgcRichEditCommands Commands { get; }` | [TsgcRichEditCommands](../types/TsgcRichEditCommands.md) |
| `TsgcRichEditController Controller { get; }` | [TsgcRichEditController](../types/TsgcRichEditController.md) |
| `TsgcRichDocument Document { get; }` | [TsgcRichDocument](../types/TsgcRichDocument.md) |
| `TsgcRichEditFormat DocumentFormat { get; set; }` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) |
| `string DocumentText { get; set; }` | `string` |
| `double DocumentWidth { get; set; }` | `double` |
| `TsgcRichFontRegistry FontRegistry { get; }` | [TsgcRichFontRegistry](../types/TsgcRichFontRegistry.md) |
| `uint FrameCount { get; }` | `uint` |
| `bool HandlesVisible { get; set; }` | `bool` |
| `int MaxFPS { get; set; }` | `int` |
| `bool Modified { get; set; }` | `bool` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcAvaloniaRichContextMenuEvent OnContextMenu { get; set; }` | [TsgcAvaloniaRichContextMenuEvent](../types/TsgcAvaloniaRichContextMenuEvent.md) |
| `TsgcUINotifyEvent OnDocumentTextChanged { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcRichLinkEvent OnLinkClick { get; set; }` | [TsgcRichLinkEvent](../types/TsgcRichLinkEvent.md) |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `string PlainText { get; set; }` | `string` |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcRichRenderer Renderer { get; }` | [TsgcRichRenderer](../types/TsgcRichRenderer.md) |
| `bool ScrollBarVisibleH { get; }` | `bool` |
| `bool ScrollBarVisibleV { get; }` | `bool` |
| `string SelText { get; }` | `string` |
| `TsgcRichSelection Selection { get; }` | [TsgcRichSelection](../types/TsgcRichSelection.md) |
| `bool ShowSpelling { get; set; }` | `bool` |
| `string Text { get; set; }` | `string` |
| `TsgcRichEditTextInputClient TextInputClient { get; }` | [TsgcRichEditTextInputClient](../types/TsgcRichEditTextInputClient.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `bool TouchMode { get; set; }` | `bool` |
| `double Zoom { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `ICommand AsCommand(TsgcRichEditCommand aCommand)` | `ICommand` |
| `void Clear()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `TsgcRichCommandState CommandState(TsgcRichEditCommand aCommand)` | [TsgcRichCommandState](../types/TsgcRichCommandState.md) |
| `void ContentChanged()` | `void` |
| `void CopyToClipboard()` | `void` |
| `TsgcRichEditPageSource CreatePrintSource()` | [TsgcRichEditPageSource](../types/TsgcRichEditPageSource.md) |
| `void CutToClipboard()` | `void` |
| `void Dispose()` | `void` |
| `void DocumentChanged()` | `void` |
| `bool ExecuteCommand(TsgcRichEditCommand aCommand)` | `bool` |
| `bool ExecuteCommand(TsgcRichEditCommand aCommand, TsgcRichCommandParam aParam)` | `bool` |
| `void ExportToPDF(string aFileName, bool aTagged)` | `void` |
| `void ExportToPDF(Stream aStream, bool aTagged)` | `void` |
| `int ExportToPNG(Stream aStream, int aPage, double aDPI)` | `int` |
| `int ExportToPNG(string aFileName, int aPage, double aDPI)` | `int` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool HitTest(Point point)` | `bool` |
| `TsgcRichEditFormat LoadFromFile(string aFileName, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) |
| `TsgcRichEditFormat LoadFromStream(Stream aStream, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) |
| `TsgcRichEditFormat LoadFromString(string aText, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void PasteAsPlainText()` | `void` |
| `void PasteFromClipboard()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `bool PrintPreview()` | `bool` |
| `void Redo()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToFile(string aFileName, TsgcRichEditFormat aFormat)` | `void` |
| `void SaveToStream(Stream aStream, TsgcRichEditFormat aFormat)` | `void` |
| `string SaveToString(TsgcRichEditFormat aFormat)` | `string` |
| `void ScrollCaretIntoView()` | `void` |
| `void SelectAll()` | `void` |
| `void Undo()` | `void` |

