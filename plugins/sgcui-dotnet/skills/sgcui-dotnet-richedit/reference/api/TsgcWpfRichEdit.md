# TsgcWpfRichEdit

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit.Wpf
host: Wpf
delphi: TsgcVCLRichEdit, TsgcFMXRichEdit (unit sgcRichEdit_VCL)

Add `using esegece.sgcRichEdit;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Namespace:** esegece.sgcRichEdit. **Package:** esegece.sgcRichEdit.Wpf.

The WPF rich text editor, the .NET counterpart of TsgcVCLRichEdit. It derives from TsgcUIWpfControl, implements IsgcUICommandSource and IDisposable, and exposes its settings as dependency properties. There is no field link: bind the document through the DocumentText dependency property.

### Binding rules

- The source is written when the keyboard focus leaves the control and the document changed since the last load or write. Typing never serialises the document, and the write never reloads it, so undo and the caret stay.
- Inside BeginInit and EndInit (XAML) DocumentText is loaded once, at EndInit, in the final DocumentFormat, so the order of the attributes does not matter.
- OnDocumentTextChanged follows every load and write of DocumentText.

See Data-Aware Editing.

### Example

```csharp
using esegece.sgcRichEdit;

public MainWindow()
{
  InitializeComponent();
  btnBold.Command = Editor.AsCommand(TsgcRichEditCommand.recBold);
}

private void SaveCopy()
{
  Editor.SaveToFile("notes.docx", TsgcRichEditFormat.refDOCX);
  Editor.ExportToPNG("notes.png", 0, 144);
}
```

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
| `SpellCheckerProperty` | `TsgcUISpellChecker` | `TsgcWpfRichEdit` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcWpfRichEdit` |
| `ZoomProperty` | `double` | `TsgcWpfRichEdit` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AsHTML { get; set; }` | `string` | The document in that format. Setting replaces the document. |
| `string AsJSON { get; set; }` | `string` | The document in that format. Setting replaces the document. |
| `string AsMarkdown { get; set; }` | `string` | The document in that format. Setting replaces the document. |
| `string AsRTF { get; set; }` | `string` | The document in that format. Setting replaces the document. |
| `string AsText { get; set; }` | `string` | The document in that format. Setting replaces the document. |
| `bool AutoOpenLinks { get; set; }` | `bool` | A Ctrl+click on an http, https or mailto link opens it when OnLinkClick did not handle it. Default false. |
| `TsgcRichEditCommands Commands { get; }` | [TsgcRichEditCommands](../types/TsgcRichEditCommands.md) | The command layer. See Actions and Commands. |
| `TsgcRichEditController Controller { get; }` | [TsgcRichEditController](../types/TsgcRichEditController.md) | The editing session. |
| `TsgcRichDocument Document { get; set; }` | [TsgcRichDocument](../types/TsgcRichDocument.md) | The document shown by the control. See TsgcRichDocument. |
| `TsgcRichEditFormat DocumentFormat { get; set; }` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | The format of DocumentText: refJSON (default), refHTML, refRTF, refMarkdown or refText; refAuto detects the format of a text it reads and writes JSON. Changing it writes the document in the new format. |
| `string DocumentText { get; set; }` | `string` | The document as text in DocumentFormat. It binds two way by default and the default UpdateSourceTrigger is LostFocus. Setting it loads the document and clears the undo history; a text that does not parse in DocumentFormat is read with format detection, then as plain text. |
| `double DocumentWidth { get; set; }` | `double` | The layout width in points; 0 (default) wraps the text at the width of the control. |
| `TsgcRichFontRegistry FontRegistry { get; set; }` | [TsgcRichFontRegistry](../types/TsgcRichFontRegistry.md) | The fonts used for layout and painting. Setting it creates the controller again. |
| `uint FrameCount { get; }` | `uint` | |
| `bool LogicalCaret { get; set; }` | `bool` | True moves the caret logically with Left and Right instead of in the arrow direction. Default false. |
| `int MaxFPS { get; set; }` | `int` | |
| `bool Modified { get; set; }` | `bool` | The document changed since it was loaded. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `Color PaperColor { get; set; }` | `Color` | The paper colour behind the document. Default White. |
| `string PlainText { get; set; }` | `string` | The document as plain text, one paragraph per line. |
| `bool ReadOnly { get; set; }` | `bool` | The user can select and copy but not edit. Default false. |
| `string SelText { get; }` | `string` | The selected text as plain text. |
| `TsgcRichSelection Selection { get; }` | [TsgcRichSelection](../types/TsgcRichSelection.md) | The current selection. |
| `bool ShowSpelling { get; set; }` | `bool` | Draws squiggles under the words that the spell check hook rejects (Commands.OnCheckWord). Default false. |
| `TsgcUISpellChecker SpellChecker { get; set; }` | [TsgcUISpellChecker](../types/TsgcUISpellChecker.md) | The spell checker of sgcUICore, not owned. With ShowSpelling the misspelled words are underlined, and a right click on one shows the spelling menu. See Spell Checking. |
| `string Text { get; set; }` | `string` | The document as plain text, one paragraph per line. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | The sgcUI theme of the control. Default utDefault. |
| `double Zoom { get; set; }` | `double` | The zoom factor, from 0.5 to 4. Default 1. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnChange` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The document changed. |
| `OnContextMenu` | [TsgcWpfRichEditContextMenuEvent](../types/TsgcWpfRichEditContextMenuEvent.md) | (object Sender, Point aPoint, ref bool aHandled). aHandled true skips the context menu of the control. |
| `OnDocumentTextChanged` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | DocumentText was loaded or written. |
| `OnLinkClick` | [TsgcWpfRichEditLinkClickEvent](../types/TsgcWpfRichEditLinkClickEvent.md) | (object Sender, string aURL, ref bool aHandled). A Ctrl+click on a link; aHandled true stops AutoOpenLinks. |
| `OnSelectionChange` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The caret or the selection moved. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `ICommand AsCommand(TsgcRichEditCommand aCommand)` | `ICommand` | An ICommand for the command, to bind buttons and menu items in XAML. |
| `void BeginInit()` | `void` | |
| `void Clear()` | `void` | Leaves an empty document. |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `TsgcRichCommandState CommandState(TsgcRichEditCommand aCommand)` | [TsgcRichCommandState](../types/TsgcRichCommandState.md) | Enabled, Checked, Mixed and the value of a command. |
| `void ContentChanged()` | `void` | |
| `void CopyToClipboard()` | `void` | Clipboard. See Clipboard. |
| `TsgcRichEditPageSource CreatePrintSource()` | [TsgcRichEditPageSource](../types/TsgcRichEditPageSource.md) | A page source with the page settings of the document. |
| `void CutToClipboard()` | `void` | Clipboard. See Clipboard. |
| `void Dispose()` | `void` | Releases the control. |
| `void DocumentChanged()` | `void` | Call it after the Document was changed outside the editing session. |
| `void EndInit()` | `void` | |
| `bool ExecuteCommand(TsgcRichEditCommand aCommand)` | `bool` | Runs a command, with an optional value. |
| `bool ExecuteCommand(TsgcRichEditCommand aCommand, TsgcRichCommandParam aParam)` | `bool` | Runs a command, with an optional value. |
| `void ExportToPDF(string aFileName, bool aTagged)` | `void` | Writes a PDF; an overload takes a Stream. The application references the esegece.sgcUICore.sgcPDF package and calls TsgcUIPDFExporter.Register() (namespace esegece.sgcUICore) first, as the Editor demos do. |
| `void ExportToPDF(Stream aStream, bool aTagged)` | `void` | Writes a PDF; an overload takes a Stream. The application references the esegece.sgcUICore.sgcPDF package and calls TsgcUIPDFExporter.Register() (namespace esegece.sgcUICore) first, as the Editor demos do. |
| `int ExportToPNG(string aFileName, int aPage, double aDPI)` | `int` | Writes one page (0 based) as PNG and returns the page count; an overload takes a Stream. |
| `int ExportToPNG(Stream aStream, int aPage, double aDPI)` | `int` | Writes one page (0 based) as PNG and returns the page count; an overload takes a Stream. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `TsgcRichEditFormat LoadFromFile(string aFileName, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | Load the document and return the format that was read. |
| `TsgcRichEditFormat LoadFromStream(Stream aStream, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | Load the document and return the format that was read. |
| `TsgcRichEditFormat LoadFromString(string aText, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | Load the document and return the format that was read. |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void PasteAsPlainText()` | `void` | Clipboard. See Clipboard. |
| `void PasteFromClipboard()` | `void` | Clipboard. See Clipboard. |
| `int Print(string aPrinterName)` | `int` | Prints and returns the page count. |
| `bool PrintPreview(string aCaption)` | `bool` | Shows the print preview. |
| `void Redo()` | `void` | Editing and view helpers. |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void SaveToFile(string aFileName, TsgcRichEditFormat aFormat)` | `void` | Save the document; refDOCX writes a Word document. |
| `void SaveToStream(Stream aStream, TsgcRichEditFormat aFormat)` | `void` | Saves the document to a stream. |
| `string SaveToString(TsgcRichEditFormat aFormat)` | `string` | Save the document; refDOCX writes a Word document. |
| `void ScrollCaretIntoView()` | `void` | Editing and view helpers. |
| `void SelectAll()` | `void` | Editing and view helpers. |
| `void Undo()` | `void` | Editing and view helpers. |

