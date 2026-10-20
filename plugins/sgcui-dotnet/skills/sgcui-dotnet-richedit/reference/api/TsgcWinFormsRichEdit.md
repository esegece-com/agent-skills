# TsgcWinFormsRichEdit

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit.WinForms
host: WinForms
delphi: TsgcVCLRichEdit, TsgcFMXRichEdit (unit sgcRichEdit_VCL)

Add `using esegece.sgcRichEdit;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string AsHTML { get; set; }` | `string` |
| `string AsJSON { get; set; }` | `string` |
| `string AsMarkdown { get; set; }` | `string` |
| `string AsRTF { get; set; }` | `string` |
| `string AsText { get; set; }` | `string` |
| `bool AutoOpenLinks { get; set; }` | `bool` |
| `Color BackColor { get; set; }` | `Color` |
| `BorderStyle BorderStyle { get; set; }` | `BorderStyle` |
| `TsgcRichEditCommands Commands { get; }` | [TsgcRichEditCommands](../types/TsgcRichEditCommands.md) |
| `TsgcRichEditController Controller { get; }` | [TsgcRichEditController](../types/TsgcRichEditController.md) |
| `string DataField { get; set; }` | `string` |
| `string DataMember { get; set; }` | `string` |
| `object DataSource { get; set; }` | `object` |
| `TsgcRichDocument Document { get; set; }` | [TsgcRichDocument](../types/TsgcRichDocument.md) |
| `string DocumentData { get; set; }` | `string` |
| `TsgcRichEditFormat DocumentFormat { get; set; }` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) |
| `string DocumentText { get; set; }` | `string` |
| `double DocumentWidth { get; set; }` | `double` |
| `TsgcRichFieldEncoding FieldEncoding { get; set; }` | [TsgcRichFieldEncoding](../types/TsgcRichFieldEncoding.md) |
| `TsgcRichEditFormat FieldFormat { get; set; }` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) |
| `TsgcRichFontRegistry FontRegistry { get; set; }` | [TsgcRichFontRegistry](../types/TsgcRichFontRegistry.md) |
| `uint FrameCount { get; }` | `uint` |
| `bool LogicalCaret { get; set; }` | `bool` |
| `int MaxFPS { get; set; }` | `int` |
| `bool Modified { get; set; }` | `bool` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `string PlainText { get; set; }` | `string` |
| `bool ReadOnly { get; set; }` | `bool` |
| `string SelText { get; }` | `string` |
| `TsgcRichSelection Selection { get; }` | [TsgcRichSelection](../types/TsgcRichSelection.md) |
| `bool ShowSpelling { get; set; }` | `bool` |
| `bool TabStop { get; set; }` | `bool` |
| `string Text { get; set; }` | `string` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `double Zoom { get; set; }` | `double` |

## Events

| Event | Handler |
| --- | --- |
| `DocumentTextChanged` | `EventHandler` |
| `OnChange` | `EventHandler` |
| `OnContextMenu` | [TsgcWinFormsRichEditContextMenuEvent](../types/TsgcWinFormsRichEditContextMenuEvent.md) |
| `OnLinkClick` | [TsgcWinFormsRichEditLinkClickEvent](../types/TsgcWinFormsRichEditLinkClickEvent.md) |
| `OnSelectionChange` | `EventHandler` |
| `PropertyChanged` | `PropertyChangedEventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `TsgcRichCommandState CommandState(TsgcRichEditCommand aCommand)` | [TsgcRichCommandState](../types/TsgcRichCommandState.md) |
| `bool CommitField()` | `bool` |
| `void ContentChanged()` | `void` |
| `void CopyToClipboard()` | `void` |
| `TsgcRichEditPageSource CreatePrintSource()` | [TsgcRichEditPageSource](../types/TsgcRichEditPageSource.md) |
| `void CutToClipboard()` | `void` |
| `void DocumentChanged()` | `void` |
| `bool ExecuteCommand(TsgcRichEditCommand aCommand)` | `bool` |
| `bool ExecuteCommand(TsgcRichEditCommand aCommand, TsgcRichCommandParam aParam)` | `bool` |
| `void ExportToPDF(string aFileName, bool aTagged)` | `void` |
| `void ExportToPDF(Stream aStream, bool aTagged)` | `void` |
| `int ExportToPNG(Stream aStream, int aPage, double aDPI)` | `int` |
| `int ExportToPNG(string aFileName, int aPage, double aDPI)` | `int` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcRichEditFormat LoadFromFile(string aFileName, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) |
| `TsgcRichEditFormat LoadFromStream(Stream aStream, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) |
| `TsgcRichEditFormat LoadFromString(string aText, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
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

