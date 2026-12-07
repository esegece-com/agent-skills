# TsgcAvaloniaRichEdit

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit.Avalonia
host: Avalonia
delphi: TsgcVCLRichEdit, TsgcFMXRichEdit (unit sgcRichEdit_VCL)

Add `using esegece.sgcRichEdit;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Namespace:** esegece.sgcRichEdit. **Package:** esegece.sgcRichEdit.Avalonia. **XAML namespace:** https://www.esegece.com/sgcui.

The Avalonia rich text editor for Windows, Linux and macOS (Avalonia 12), the .NET counterpart of TsgcFMXRichEdit. It derives from TsgcUIAvaloniaControl, implements IsgcUICommandSource and IDisposable, owns a TsgcRichDocument, a TsgcRichEditController and a TsgcRichRenderer, and shares one font registry with every Avalonia rich edit of the process. It supports touch editing (long press selection, selection handles, pan, pinch to zoom). There is no field link: bind the document through the DocumentText styled property.

### Differences with WinForms and WPF

- No AutoOpenLinks and no LogicalCaret.
- FontRegistry is read only (the shared registry).
- The paper colour is Color, a uint in 0xAARRGGBB form where 0 means the theme background (PaperColor on WPF, BackColor on WinForms).
- Events are delegate properties with one handler, as in Delphi, not .NET events.
- OnLinkClick has the Delphi signature with the link id and no aHandled.

### Example

```csharp
using esegece.sgcRichEdit;

public MainWindow()
{
  InitializeComponent();
  btnBold.Command = Editor.AsCommand(TsgcRichEditCommand.recBold);
  Editor.Color = 0xFFFDF6E3;
  Editor.OnLinkClick = (Sender, aLinkId, aURL) => Console.WriteLine(aURL);
}
```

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

| Property | Type | Description |
| --- | --- | --- |
| `string AsHTML { get; set; }` | `string` | The document in that format of the format registry. Writing loads the text and replaces the document. |
| `string AsJSON { get; set; }` | `string` | The document in that format of the format registry. Writing loads the text and replaces the document. |
| `string AsMarkdown { get; set; }` | `string` | The document in that format of the format registry. Writing loads the text and replaces the document. |
| `string AsRTF { get; set; }` | `string` | The document in that format of the format registry. Writing loads the text and replaces the document. |
| `string AsText { get; set; }` | `string` | The document in that format of the format registry. Writing loads the text and replaces the document. |
| `bool CaretBlinkOn { get; }` | `bool` | The blinking caret is in its visible phase. |
| `uint Color { get; set; }` | `uint` | The paper colour, 0xAARRGGBB; 0 uses the theme background. |
| `TsgcRichEditCommands Commands { get; }` | [TsgcRichEditCommands](../types/TsgcRichEditCommands.md) | The command layer. See Actions and Commands. |
| `TsgcRichEditController Controller { get; }` | [TsgcRichEditController](../types/TsgcRichEditController.md) | The editing session. |
| `TsgcRichDocument Document { get; }` | [TsgcRichDocument](../types/TsgcRichDocument.md) | The document shown by the control. See TsgcRichDocument. |
| `TsgcRichEditFormat DocumentFormat { get; set; }` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | The format of DocumentText, refJSON by default. |
| `string DocumentText { get; set; }` | `string` | The document as text in DocumentFormat, two way by default. Setting it loads the document through the format registry and clears the undo history; the source is written back when the document changed. See Data-Aware Editing. |
| `double DocumentWidth { get; set; }` | `double` | The layout width in points; 0 wraps the text at the width of the control. |
| `TsgcRichFontRegistry FontRegistry { get; }` | [TsgcRichFontRegistry](../types/TsgcRichFontRegistry.md) | The shared font registry, created by the first control and dropped with the last one. |
| `uint FrameCount { get; }` | `uint` | |
| `bool HandlesVisible { get; set; }` | `bool` | The two touch selection handles are shown. |
| `int MaxFPS { get; set; }` | `int` | |
| `bool Modified { get; set; }` | `bool` | True when the document changed since it was loaded or since Modified was set to False. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The document changed. |
| `TsgcAvaloniaRichContextMenuEvent OnContextMenu { get; set; }` | [TsgcAvaloniaRichContextMenuEvent](../types/TsgcAvaloniaRichContextMenuEvent.md) | (object Sender, Point aPoint, ref bool aHandled). The point is in DIPs of the control. |
| `TsgcUINotifyEvent OnDocumentTextChanged { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | DocumentText was loaded or written. |
| `TsgcRichLinkEvent OnLinkClick { get; set; }` | [TsgcRichLinkEvent](../types/TsgcRichLinkEvent.md) | (object Sender, int aLinkId, string aURL). A Ctrl+click on a link. |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The caret or the selection moved. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `string PlainText { get; set; }` | `string` | The document as plain text, one paragraph per line. Writing replaces the document. |
| `bool ReadOnly { get; set; }` | `bool` | The user can select and copy but not edit. |
| `TsgcRichRenderer Renderer { get; }` | [TsgcRichRenderer](../types/TsgcRichRenderer.md) | The renderer that paints the document. |
| `bool ScrollBarVisibleH { get; }` | `bool` | The vertical or horizontal scroll bar is shown. |
| `bool ScrollBarVisibleV { get; }` | `bool` | The vertical or horizontal scroll bar is shown. |
| `string SelText { get; }` | `string` | The selected text as plain text. Read only. |
| `TsgcRichSelection Selection { get; }` | [TsgcRichSelection](../types/TsgcRichSelection.md) | The current selection. |
| `bool ShowSpelling { get; set; }` | `bool` | Draws squiggles under the words that the spell check hook rejects (Commands.OnCheckWord). |
| `TsgcUISpellChecker SpellChecker { get; set; }` | [TsgcUISpellChecker](../types/TsgcUISpellChecker.md) | The spell checker of sgcUICore, not owned. With ShowSpelling the misspelled words are underlined, and a right click on one shows the spelling menu. See Spell Checking. |
| `string Text { get; set; }` | `string` | The document as plain text, one paragraph per line. Writing replaces the document. |
| `TsgcRichEditTextInputClient TextInputClient { get; }` | [TsgcRichEditTextInputClient](../types/TsgcRichEditTextInputClient.md) | |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | The sgcUI theme of the control. |
| `bool TouchMode { get; set; }` | `bool` | Any pointer behaves as touch: a drag pans and a tap places the caret. |
| `double Zoom { get; set; }` | `double` | The zoom factor, from 0.5 to 4. Ctrl+wheel and a pinch change it. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `ICommand AsCommand(TsgcRichEditCommand aCommand)` | `ICommand` | An ICommand for the command, for XAML bindings. |
| `void Clear()` | `void` | Empty the document, or report a change made outside the editing session. |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `TsgcRichCommandState CommandState(TsgcRichEditCommand aCommand)` | [TsgcRichCommandState](../types/TsgcRichCommandState.md) | Enabled, Checked, Mixed and the value of a command. |
| `void ContentChanged()` | `void` | |
| `void CopyToClipboard()` | `void` | Clipboard. See Clipboard. |
| `TsgcRichEditPageSource CreatePrintSource()` | [TsgcRichEditPageSource](../types/TsgcRichEditPageSource.md) | A page source with the page settings of the document. |
| `void CutToClipboard()` | `void` | Clipboard. See Clipboard. |
| `void Dispose()` | `void` | Releases the control. |
| `void DocumentChanged()` | `void` | Empty the document, or report a change made outside the editing session. |
| `bool ExecuteCommand(TsgcRichEditCommand aCommand)` | `bool` | Runs a command, with an optional value. |
| `bool ExecuteCommand(TsgcRichEditCommand aCommand, TsgcRichCommandParam aParam)` | `bool` | Runs a command, with an optional value. |
| `void ExportToPDF(string aFileName, bool aTagged)` | `void` | Writes a PDF; an overload takes a Stream. The application calls TsgcUIPDFExporter.Register() of esegece.sgcUICore.sgcPDF first. |
| `void ExportToPDF(Stream aStream, bool aTagged)` | `void` | Writes a PDF; an overload takes a Stream. The application calls TsgcUIPDFExporter.Register() of esegece.sgcUICore.sgcPDF first. |
| `int ExportToPNG(Stream aStream, int aPage, double aDPI)` | `int` | Writes one page (0 based) as PNG and returns the page count; an overload takes a Stream. |
| `int ExportToPNG(string aFileName, int aPage, double aDPI)` | `int` | Writes one page (0 based) as PNG and returns the page count; an overload takes a Stream. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `TsgcRichEditFormat LoadFromFile(string aFileName, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | Load the document and return the format that was read. |
| `TsgcRichEditFormat LoadFromStream(Stream aStream, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | Load the document and return the format that was read. |
| `TsgcRichEditFormat LoadFromString(string aText, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | Load the document and return the format that was read. |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void PasteAsPlainText()` | `void` | Clipboard. See Clipboard. |
| `void PasteFromClipboard()` | `void` | Clipboard. See Clipboard. |
| `void Print(bool aShowDialog)` | `void` | Prints the document, with the print dialog by default. |
| `bool PrintPreview()` | `bool` | Shows the print preview. |
| `void Redo()` | `void` | Editing and view helpers. |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void SaveToFile(string aFileName, TsgcRichEditFormat aFormat)` | `void` | Save the document; refDOCX writes a Word document. |
| `void SaveToStream(Stream aStream, TsgcRichEditFormat aFormat)` | `void` | Save the document; refDOCX writes a Word document. |
| `string SaveToString(TsgcRichEditFormat aFormat)` | `string` | Save the document; refDOCX writes a Word document. |
| `void ScrollCaretIntoView()` | `void` | Editing and view helpers. |
| `void SelectAll()` | `void` | Editing and view helpers. |
| `void Undo()` | `void` | Editing and view helpers. |

