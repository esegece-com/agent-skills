# TsgcWpfCodeEdit

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit.Wpf
host: Wpf
delphi: TsgcVCLCodeEdit, TsgcFMXCodeEdit (unit sgcRichEdit_Code_VCL)

Add `using esegece.sgcRichEdit;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Namespace:** esegece.sgcRichEdit. **Package:** esegece.sgcRichEdit.Wpf (.NET Framework 4.7.2 and .NET 8, 9 and 10).

The WPF code editor. It derives from TsgcUIWpfControl, implements IsgcUICommandSource and IDisposable, and has the members of TsgcWinFormsCodeEdit. See Code Editor.

### Platform notes

- IME: the TextComposition events of WPF; IMM32 only places the candidate window.
- Accessibility: UI Automation Text pattern through the automation peer, fold marker buttons and live announcements.
- The text boxes of the find bar show their prompt in the tooltip and the accessible name.

### Example

```csharp
using esegece.sgcRichEdit;

// MainWindow.xaml
// <Window xmlns:sgc="clr-namespace:esegece.sgcRichEdit;assembly=esegece.sgcRichEdit.Wpf" ...>
//   <sgc:TsgcWpfCodeEdit x:Name="codeEdit" Language="JavaScript" TabSize="2" />

codeEdit.LoadFromFile("app.js");
codeEdit.OnChange += Sender => lblLines.Content = codeEdit.LineCount + " lines";
codeEdit.ShowFindBar(TsgcCodeFindBarMode.cxwFind);
```

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfCodeEdit x:Name="WpfCodeEdit1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `FontNameProperty` | `string` | `TsgcWpfCodeEdit` |
| `FontSizeProperty` | `double` | `TsgcWpfCodeEdit` |
| `HighlightCurrentLineProperty` | `bool` | `TsgcWpfCodeEdit` |
| `IndentModeProperty` | `TsgcCodeIndentMode` | `TsgcWpfCodeEdit` |
| `InsertSpacesProperty` | `bool` | `TsgcWpfCodeEdit` |
| `LanguageProperty` | `string` | `TsgcWpfCodeEdit` |
| `MatchBracketsProperty` | `bool` | `TsgcWpfCodeEdit` |
| `ReadOnlyProperty` | `bool` | `TsgcWpfCodeEdit` |
| `ShowFoldingProperty` | `bool` | `TsgcWpfCodeEdit` |
| `ShowLineNumbersProperty` | `bool` | `TsgcWpfCodeEdit` |
| `ShowWhitespaceProperty` | `bool` | `TsgcWpfCodeEdit` |
| `TabSizeProperty` | `int` | `TsgcWpfCodeEdit` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcWpfCodeEdit` |
| `UndoLimitProperty` | `int` | `TsgcWpfCodeEdit` |
| `WantTabsProperty` | `bool` | `TsgcWpfCodeEdit` |
| `ZoomProperty` | `double` | `TsgcWpfCodeEdit` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcCodePos CaretPos { get; set; }` | [TsgcCodePos](../types/TsgcCodePos.md) | The caret, 0 based Line and Col. |
| `TsgcCodeColors Colors { get; }` | [TsgcCodeColors](../types/TsgcCodeColors.md) | Token styles (`Colors[TsgcCodeTokenKind.cxtKeyword]`) and view colours. A theme change loads them again. |
| `TsgcCodeEditCommandSource Commands { get; }` | [TsgcCodeEditCommandSource](../types/TsgcCodeEditCommandSource.md) | The commands for menus, ribbons and the command palette. |
| `TsgcCodeEditController Controller { get; }` | [TsgcCodeEditController](../types/TsgcCodeEditController.md) | The editing engine. |
| `TsgcCodeEncoding Encoding { get; set; }` | [TsgcCodeEncoding](../types/TsgcCodeEncoding.md) | The encoding of the save, default cxeUTF8; a load sets it to the encoding it detected. |
| `TsgcWpfCodeFindBar FindBar { get; }` | `TsgcWpfCodeFindBar` | The find bar. |
| `string FontName { get; set; }` | `string` | The font, default Consolas, 10 points. |
| `double FontSize { get; set; }` | `double` | The font, default Consolas, 10 points. |
| `uint FrameCount { get; }` | `uint` | |
| `bool HighlightCurrentLine { get; set; }` | `bool` | Gutter, fold column, current line fill and bracket matching. Default true. |
| `TsgcCodeIndentMode IndentMode { get; set; }` | [TsgcCodeIndentMode](../types/TsgcCodeIndentMode.md) | cxiNone, cxiKeep or cxiSmart (default). |
| `bool InsertSpaces { get; set; }` | `bool` | The tab stops (1 to 16, default 4) and whether Tab inserts spaces (default true). |
| `string Language { get; set; }` | `string` | The registered highlighter: JSON, SQL, Pascal, CSharp (or C#), JavaScript, XML, Markdown or your own. Empty (default) is plain text. |
| `int LineCount { get; }` | `int` | The text changed since the last load or save; the number of lines. Read only. |
| `TsgcCodeLineEnding LineEnding { get; set; }` | [TsgcCodeLineEnding](../types/TsgcCodeLineEnding.md) | The line break written by Text and the save; a load sets it to the first line break of the file. |
| `IList<string> Lines { get; set; }` | `IList<string>` | A view of the lines over the buffer. |
| `bool MatchBrackets { get; set; }` | `bool` | Gutter, fold column, current line fill and bracket matching. Default true. |
| `int MaxFPS { get; set; }` | `int` | |
| `bool Modified { get; }` | `bool` | The text changed since the last load or save; the number of lines. Read only. |
| `TsgcCodeTokenStyleEvent OnGetTokenStyle { get; set; }` | [TsgcCodeTokenStyleEvent](../types/TsgcCodeTokenStyleEvent.md) | (object Sender, int aLine, TsgcCodeToken aToken, ref TsgcCodeStyle aStyle). Changes the style of a token before it is painted. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `bool Overwrite { get; set; }` | `bool` | Overwrite mode. |
| `bool ReadOnly { get; set; }` | `bool` | The user can select, copy, find and fold but not edit. Default false. |
| `int SelLength { get; set; }` | `int` | The selection; SelStart and SelLength are flat offsets where a line break counts as one character. |
| `int SelStart { get; set; }` | `int` | The selection; SelStart and SelLength are flat offsets where a line break counts as one character. |
| `string SelText { get; set; }` | `string` | The selection; SelStart and SelLength are flat offsets where a line break counts as one character. |
| `bool ShowFolding { get; set; }` | `bool` | Gutter, fold column, current line fill and bracket matching. Default true. |
| `bool ShowLineNumbers { get; set; }` | `bool` | Gutter, fold column, current line fill and bracket matching. Default true. |
| `bool ShowWhitespace { get; set; }` | `bool` | Dots for spaces and arrows for tabs. Default false. |
| `int TabSize { get; set; }` | `int` | The tab stops (1 to 16, default 4) and whether Tab inserts spaces (default true). |
| `string Text { get; set; }` | `string` | The whole text. Setting it is not undoable and clears the undo history. Text is a plain property, not a dependency property, so it cannot be bound. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | The sgcUI theme; it selects the token palette and the colours of the view. Default utDefault. |
| `int UndoLimit { get; set; }` | `int` | The number of undo steps. Default 1000. |
| `TsgcCodeView View { get; }` | [TsgcCodeView](../types/TsgcCodeView.md) | Metrics, layout, painting and hit testing. |
| `bool WantTabs { get; set; }` | `bool` | Tab and Shift+Tab indent and outdent; false leaves Tab to the window. Default true. |
| `double Zoom { get; set; }` | `double` | The zoom factor, from 0.5 to 4. Default 1. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnChange` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The text changed. |
| `OnContextMenu` | [TsgcWpfCodeEditContextMenuEvent](../types/TsgcWpfCodeEditContextMenuEvent.md) | (object Sender, Point aPoint, ref bool aHandled). aHandled true skips the context menu of the control. |
| `OnModifiedChange` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | Modified changed. |
| `OnSelectionChange` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The caret or the selection moved. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void BeginUpdate()` | `void` | Group several edits into one undo step and one repaint. |
| `bool CanRedo()` | `bool` | Undo and redo. |
| `bool CanUndo()` | `bool` | Undo and redo. |
| `void Clear()` | `void` | Leaves an empty text. |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `void CopyToClipboard()` | `void` | Clipboard (plain Unicode text) and selection. |
| `ContextMenu CreateDefaultMenu()` | `ContextMenu` | |
| `void CutToClipboard()` | `void` | Clipboard (plain Unicode text) and selection. |
| `void Dispose()` | `void` | |
| `void EndUpdate()` | `void` | Group several edits into one undo step and one repaint. |
| `bool ExecuteCommand(TsgcCodeCommand aCommand)` | `bool` | Runs a command; False when it is disabled. |
| `bool Find(string aText, TsgcCodeFindOptions aOptions)` | `bool` | Selects the next match from the caret. See Code Find and Replace. |
| `bool FindNext()` | `bool` | Repeat the search. |
| `bool FindPrevious()` | `bool` | Repeat the search. |
| `void FoldAll()` | `void` | Collapse or expand every fold region. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `void GoToLine(int aLine)` | `void` | Moves the caret to a 1 based line. |
| `void HideFindBar()` | `void` | Open or close the find bar (cxwFind, cxwReplace, cxwGoToLine). |
| `void InsertText(string aText)` | `void` | Replaces the selection with a text, as one undo step. |
| `void LoadFromFile(string aFileName)` | `void` | Loads a text and detects its encoding and line ending. LoadFromFile also sets Language from the extension when Language is empty. Clears the undo history. |
| `void LoadFromStream(Stream aStream)` | `void` | Loads a text and detects its encoding and line ending. LoadFromFile also sets Language from the extension when Language is empty. Clears the undo history. |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void PasteFromClipboard()` | `void` | Clipboard (plain Unicode text) and selection. |
| `void Redo()` | `void` | Undo and redo. |
| `void RenderPNG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | Renders the visible text to a PNG image. |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `int ReplaceAll(string aText, string aReplace, TsgcCodeFindOptions aOptions)` | `int` | Replaces every match as one undo step and returns the count. |
| `void SaveToFile(string aFileName)` | `void` | Saves the text with Encoding and LineEnding, and clears Modified. |
| `void SaveToStream(Stream aStream)` | `void` | Saves the text with Encoding and LineEnding, and clears Modified. |
| `void SelectAll()` | `void` | Clipboard (plain Unicode text) and selection. |
| `void ShowFindBar(TsgcCodeFindBarMode aMode)` | `void` | Open or close the find bar (cxwFind, cxwReplace, cxwGoToLine). |
| `void Undo()` | `void` | Undo and redo. |
| `void UnfoldAll()` | `void` | Collapse or expand every fold region. |

