# TsgcWpfRichEdit

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit.Wpf
host: Wpf
delphi: TsgcVCLRichEdit, TsgcFMXRichEdit (unit sgcRichEdit_VCL)

Add `using esegece.sgcRichEdit;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfRichEdit x:Name="WpfRichEdit1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AutoOpenLinksProperty` | `bool` | `TsgcWpfRichEdit` |
| `DocumentFormatProperty` | `TsgcRichEditFormat` | `TsgcWpfRichEdit` |
| `DocumentTextProperty` | `string` | `TsgcWpfRichEdit` |
| `DocumentWidthProperty` | `double` | `TsgcWpfRichEdit` |
| `LogicalCaretProperty` | `bool` | `TsgcWpfRichEdit` |
| `PaperColorProperty` | `Color` | `TsgcWpfRichEdit` |
| `ReadOnlyProperty` | `bool` | `TsgcWpfRichEdit` |
| `ShowSpellingProperty` | `bool` | `TsgcWpfRichEdit` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcWpfRichEdit` |
| `ZoomProperty` | `double` | `TsgcWpfRichEdit` |

## Properties

| Property | Type |
| --- | --- |
| `string AsHTML { get; set; }` | `string` |
| `string AsJSON { get; set; }` | `string` |
| `string AsMarkdown { get; set; }` | `string` |
| `string AsRTF { get; set; }` | `string` |
| `string AsText { get; set; }` | `string` |
| `bool AutoOpenLinks { get; set; }` | `bool` |
| `TsgcRichEditCommands Commands { get; }` | [TsgcRichEditCommands](../types/TsgcRichEditCommands.md) |
| `TsgcRichEditController Controller { get; }` | [TsgcRichEditController](../types/TsgcRichEditController.md) |
| `TsgcRichDocument Document { get; set; }` | [TsgcRichDocument](../types/TsgcRichDocument.md) |
| `TsgcRichEditFormat DocumentFormat { get; set; }` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) |
| `string DocumentText { get; set; }` | `string` |
| `double DocumentWidth { get; set; }` | `double` |
| `TsgcRichFontRegistry FontRegistry { get; set; }` | [TsgcRichFontRegistry](../types/TsgcRichFontRegistry.md) |
| `uint FrameCount { get; }` | `uint` |
| `bool LogicalCaret { get; set; }` | `bool` |
| `int MaxFPS { get; set; }` | `int` |
| `bool Modified { get; set; }` | `bool` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `Color PaperColor { get; set; }` | `Color` |
| `string PlainText { get; set; }` | `string` |
| `bool ReadOnly { get; set; }` | `bool` |
| `string SelText { get; }` | `string` |
| `TsgcRichSelection Selection { get; }` | [TsgcRichSelection](../types/TsgcRichSelection.md) |
| `bool ShowSpelling { get; set; }` | `bool` |
| `string Text { get; set; }` | `string` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `double Zoom { get; set; }` | `double` |

## Events

| Event | Handler |
| --- | --- |
| `OnChange` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `OnContextMenu` | [TsgcWpfRichEditContextMenuEvent](../types/TsgcWpfRichEditContextMenuEvent.md) |
| `OnDocumentTextChanged` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `OnLinkClick` | [TsgcWpfRichEditLinkClickEvent](../types/TsgcWpfRichEditLinkClickEvent.md) |
| `OnSelectionChange` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `ICommand AsCommand(TsgcRichEditCommand aCommand)` | `ICommand` |
| `void BeginInit()` | `void` |
| `void Clear()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `TsgcRichCommandState CommandState(TsgcRichEditCommand aCommand)` | [TsgcRichCommandState](../types/TsgcRichCommandState.md) |
| `void ContentChanged()` | `void` |
| `void CopyToClipboard()` | `void` |
| `TsgcRichEditPageSource CreatePrintSource()` | [TsgcRichEditPageSource](../types/TsgcRichEditPageSource.md) |
| `void CutToClipboard()` | `void` |
| `void Dispose()` | `void` |
| `void DocumentChanged()` | `void` |
| `void EndInit()` | `void` |
| `bool ExecuteCommand(TsgcRichEditCommand aCommand)` | `bool` |
| `bool ExecuteCommand(TsgcRichEditCommand aCommand, TsgcRichCommandParam aParam)` | `bool` |
| `void ExportToPDF(string aFileName, bool aTagged)` | `void` |
| `void ExportToPDF(Stream aStream, bool aTagged)` | `void` |
| `int ExportToPNG(string aFileName, int aPage, double aDPI)` | `int` |
| `int ExportToPNG(Stream aStream, int aPage, double aDPI)` | `int` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcRichEditFormat LoadFromFile(string aFileName, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) |
| `TsgcRichEditFormat LoadFromStream(Stream aStream, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) |
| `TsgcRichEditFormat LoadFromString(string aText, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void PasteAsPlainText()` | `void` |
| `void PasteFromClipboard()` | `void` |
| `int Print(string aPrinterName)` | `int` |
| `bool PrintPreview(string aCaption)` | `bool` |
| `void Redo()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToFile(string aFileName, TsgcRichEditFormat aFormat)` | `void` |
| `void SaveToStream(Stream aStream, TsgcRichEditFormat aFormat)` | `void` |
| `string SaveToString(TsgcRichEditFormat aFormat)` | `string` |
| `void ScrollCaretIntoView()` | `void` |
| `void SelectAll()` | `void` |
| `void Undo()` | `void` |

