# TsgcWinFormsRichEdit

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit.WinForms
host: WinForms
delphi: TsgcVCLRichEdit, TsgcFMXRichEdit (unit sgcRichEdit_VCL)

Add `using esegece.sgcRichEdit;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Namespace:** esegece.sgcRichEdit. **Package:** esegece.sgcRichEdit.WinForms (the designer for .NET 8 and later is in esegece.sgcRichEdit.WinForms.Design).

The Windows Forms rich text editor, the .NET counterpart of TsgcVCLRichEdit and TsgcVCLDBRichEdit in one class. It derives from TsgcUIWinFormsControl, implements IsgcUICommandSource and has the members of the VCL control with the same names, plus data binding through DocumentText or a field link (DataSource, DataMember, DataField).

### Field link

DataSource, DataMember and DataField bind the document to a member of the current row, with the rules of the sgcEditors WinForms field link: the document is read on a position change, a list reset and a change of rows the user is not editing (null and DBNull give one empty paragraph); it is written back on Leave and Validating, then EndCurrentEdit; Escape with no active composition reverts; a read only member, a list that does not allow edits or no current row make the control read only; the undo history is cleared on every row change. See Data-Aware Editing.

### Designer

The smart tag lists Theme, Data Source, Data Member and Data Field. The verbs are Edit document... (a document editor; OK writes DocumentData as an undoable change), Load from file... (JSON, RTF, HTML, Markdown or text, format detected) and Clear.

### Example

```csharp
using esegece.sgcRichEdit;

TsgcWinFormsRichEdit oEditor = new TsgcWinFormsRichEdit();
oEditor.Dock = DockStyle.Fill;
oEditor.Zoom = 1.25;
Controls.Add(oEditor);

oEditor.LoadFromFile("letter.rtf");
oEditor.ExecuteCommand(TsgcRichEditCommand.recBold);
oEditor.SaveToFile("letter.docx", TsgcRichEditFormat.refDOCX);

oEditor.OnLinkClick += (object Sender, string aURL, ref bool aHandled) =>
{
  aHandled = MessageBox.Show("Open " + aURL + "?", "Link",
    MessageBoxButtons.YesNo) != DialogResult.Yes;
};

// bind the document to the Notes column, as RTF
oEditor.DocumentFormat = TsgcRichEditFormat.refRTF;
oEditor.DataBindings.Add("DocumentText", bsCustomers, "Notes", true,
  DataSourceUpdateMode.OnValidation);
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AsHTML { get; set; }` | `string` | The document in that format. Setting replaces the document. |
| `string AsJSON { get; set; }` | `string` | The document in that format. Setting replaces the document. |
| `string AsMarkdown { get; set; }` | `string` | The document in that format. Setting replaces the document. |
| `string AsRTF { get; set; }` | `string` | The document in that format. Setting replaces the document. |
| `string AsText { get; set; }` | `string` | The document in that format. Setting replaces the document. |
| `bool AutoOpenLinks { get; set; }` | `bool` | A Ctrl+click on an http, https or mailto link opens it when OnLinkClick did not handle it. Default false. |
| `Color BackColor { get; set; }` | `Color` | The paper colour behind the document. Default White. |
| `BorderStyle BorderStyle { get; set; }` | `BorderStyle` | The frame of the control. Default Fixed3D. Fixed3D and FixedSingle draw a 1 px frame in the Border colour of the theme (in high contrast the window text colour), not the Windows 3D edge. None draws no frame. |
| `TsgcRichEditCommands Commands { get; }` | [TsgcRichEditCommands](../types/TsgcRichEditCommands.md) | The command layer. See Actions and Commands. |
| `TsgcRichEditController Controller { get; }` | [TsgcRichEditController](../types/TsgcRichEditController.md) | The editing session. |
| `string DataField { get; set; }` | `string` | The member of the current row that holds the document (string or byte[]). |
| `string DataMember { get; set; }` | `string` | The list of the data source. |
| `object DataSource { get; set; }` | `object` | The data source of the field link (a BindingSource, DataTable, list...). |
| `TsgcRichDocument Document { get; set; }` | [TsgcRichDocument](../types/TsgcRichDocument.md) | The document shown by the control. See TsgcRichDocument. |
| `string DocumentData { get; set; }` | `string` | The document stored by the designer (native JSON, localizable, so it goes to the .resx). A bound control does not persist it. |
| `TsgcRichEditFormat DocumentFormat { get; set; }` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | The format of DocumentText. Default refJSON; refAuto detects on read and writes back in the format read. |
| `string DocumentText { get; set; }` | `string` | The document as text in DocumentFormat, marked Bindable for DataBindings.Add. Setting it loads the text (refAuto detects the format) and clears the undo history; setting the value just read does not reload. |
| `double DocumentWidth { get; set; }` | `double` | The layout width in points; 0 wraps the text at the client width. |
| `TsgcRichFieldEncoding FieldEncoding { get; set; }` | [TsgcRichFieldEncoding](../types/TsgcRichFieldEncoding.md) | The text encoding of the field. Default rfeAuto. |
| `TsgcRichEditFormat FieldFormat { get; set; }` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | The format of the field. Default refAuto. |
| `TsgcRichFontRegistry FontRegistry { get; set; }` | [TsgcRichFontRegistry](../types/TsgcRichFontRegistry.md) | The fonts used for layout and painting. |
| `uint FrameCount { get; }` | `uint` | |
| `bool LogicalCaret { get; set; }` | `bool` | True moves the caret logically with Left and Right instead of in the arrow direction. Default false. |
| `int MaxFPS { get; set; }` | `int` | |
| `bool Modified { get; set; }` | `bool` | The document changed since it was loaded. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `string PlainText { get; set; }` | `string` | The document as plain text, one paragraph per line. |
| `bool ReadOnly { get; set; }` | `bool` | The user can select and copy but not edit. Default false. |
| `string SelText { get; }` | `string` | The selected text as plain text. |
| `TsgcRichSelection Selection { get; }` | [TsgcRichSelection](../types/TsgcRichSelection.md) | The current selection. |
| `bool ShowSpelling { get; set; }` | `bool` | Draws squiggles under the words that the spell check hook rejects (Commands.OnCheckWord). Default false. |
| `TsgcUISpellChecker SpellChecker { get; set; }` | [TsgcUISpellChecker](../types/TsgcUISpellChecker.md) | The spell checker of sgcUICore, not owned. With ShowSpelling the misspelled words are underlined, and a right click on one shows the spelling menu. See Spell Checking. |
| `bool TabStop { get; set; }` | `bool` | Default true. |
| `string Text { get; set; }` | `string` | The document as plain text, one paragraph per line. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | The sgcUI theme of the control. Default utDefault. |
| `double Zoom { get; set; }` | `double` | The zoom factor, from 0.5 to 4. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `DocumentTextChanged` | `EventHandler` | DocumentText changed, for data binding. |
| `OnChange` | `EventHandler` | The document changed. |
| `OnContextMenu` | [TsgcWinFormsRichEditContextMenuEvent](../types/TsgcWinFormsRichEditContextMenuEvent.md) | (object Sender, Point aPoint, ref bool aHandled). aHandled true skips the context menu of the control. |
| `OnLinkClick` | [TsgcWinFormsRichEditLinkClickEvent](../types/TsgcWinFormsRichEditLinkClickEvent.md) | (object Sender, string aURL, ref bool aHandled). A Ctrl+click on a link; aHandled true stops AutoOpenLinks. |
| `OnSelectionChange` | `EventHandler` | The caret or the selection moved. |
| `PropertyChanged` | `PropertyChangedEventHandler` | INotifyPropertyChanged for DocumentText. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Clear()` | `void` | Leaves an empty document. |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `TsgcRichCommandState CommandState(TsgcRichEditCommand aCommand)` | [TsgcRichCommandState](../types/TsgcRichCommandState.md) | Enabled, Checked, Mixed and the value of a command. |
| `bool CommitField()` | `bool` | Writes a changed document into the current row now (also done on focus loss and Validating) and clears Modified; false when the member refused it. |
| `void ContentChanged()` | `void` | |
| `void CopyToClipboard()` | `void` | Clipboard with the private format, RTF, CF_HTML, PNG, CF_DIB and Unicode text. See Clipboard. |
| `TsgcRichEditPageSource CreatePrintSource()` | [TsgcRichEditPageSource](../types/TsgcRichEditPageSource.md) | A page source with the page settings of the document. |
| `void CutToClipboard()` | `void` | Clipboard with the private format, RTF, CF_HTML, PNG, CF_DIB and Unicode text. See Clipboard. |
| `void DocumentChanged()` | `void` | Call it after the Document was changed outside the editing session. |
| `bool ExecuteCommand(TsgcRichEditCommand aCommand)` | `bool` | Runs a command, with an optional value. |
| `bool ExecuteCommand(TsgcRichEditCommand aCommand, TsgcRichCommandParam aParam)` | `bool` | Runs a command, with an optional value. |
| `void ExportToPDF(string aFileName, bool aTagged)` | `void` | Writes a PDF; an overload takes a Stream. The application references the esegece.sgcUICore.sgcPDF package and calls TsgcUIPDFExporter.Register() (namespace esegece.sgcUICore) first, as the Editor demos do. |
| `void ExportToPDF(Stream aStream, bool aTagged)` | `void` | Writes a PDF; an overload takes a Stream. The application references the esegece.sgcUICore.sgcPDF package and calls TsgcUIPDFExporter.Register() (namespace esegece.sgcUICore) first, as the Editor demos do. |
| `int ExportToPNG(Stream aStream, int aPage, double aDPI)` | `int` | Writes one page (0 based) as PNG and returns the page count; an overload takes a Stream. |
| `int ExportToPNG(string aFileName, int aPage, double aDPI)` | `int` | Writes one page (0 based) as PNG and returns the page count; an overload takes a Stream. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `TsgcRichEditFormat LoadFromFile(string aFileName, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | Loads a file and returns the format that was read. LoadFromStream(Stream, ...) and LoadFromString(string, ...) load a stream or a string. |
| `TsgcRichEditFormat LoadFromStream(Stream aStream, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | Loads a stream. |
| `TsgcRichEditFormat LoadFromString(string aText, TsgcRichEditFormat aFormat)` | [TsgcRichEditFormat](../types/TsgcRichEditFormat.md) | Loads a string. |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` | |
| `void OverlayChanged()` | `void` | |
| `void PasteAsPlainText()` | `void` | Clipboard with the private format, RTF, CF_HTML, PNG, CF_DIB and Unicode text. See Clipboard. |
| `void PasteFromClipboard()` | `void` | Clipboard with the private format, RTF, CF_HTML, PNG, CF_DIB and Unicode text. See Clipboard. |
| `int Print(string aPrinterName)` | `int` | Prints without a dialog and returns the page count. |
| `bool PrintPreview(string aCaption)` | `bool` | Shows the print preview. |
| `void Redo()` | `void` | Editing and view helpers. |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void SaveToFile(string aFileName, TsgcRichEditFormat aFormat)` | `void` | Saves the document; refDOCX writes a Word document. SaveToStream(Stream, aFormat = refJSON) and SaveToString(aFormat = refJSON) save to a stream or a string. |
| `void SaveToStream(Stream aStream, TsgcRichEditFormat aFormat)` | `void` | Saves the document to a stream. |
| `string SaveToString(TsgcRichEditFormat aFormat)` | `string` | Returns the document as a string in a text format. |
| `void ScrollCaretIntoView()` | `void` | Editing and view helpers. |
| `void SelectAll()` | `void` | Editing and view helpers. |
| `void Undo()` | `void` | Editing and view helpers. |

