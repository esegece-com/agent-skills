# TsgcRichEditOps

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `bool CanRedo { get; }` | `bool` |
| `bool CanUndo { get; }` | `bool` |
| `int ChangeCount { get; }` | `int` |
| `int CoalesceInterval { get; set; }` | `int` |
| `TsgcRichDocument Document { get; }` | [TsgcRichDocument](TsgcRichDocument.md) |
| `bool Modified { get; set; }` | `bool` |
| `TsgcRichChangeEvent OnChange { get; set; }` | `TsgcRichChangeEvent` |
| `TsgcRichSelection Selection { get; set; }` | [TsgcRichSelection](TsgcRichSelection.md) |
| `TsgcRichUndoStack UndoStack { get; }` | `TsgcRichUndoStack` |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `int AddList(bool aNumbered)` | `int` |
| `void AddObserver(TsgcRichChangeEvent aEvent)` | `void` |
| `void BeginLoad()` | `void` |
| `void BeginUpdate(string aCaption)` | `void` |
| `void ChangeListLevel(TsgcRichSelection aSelection, int aDelta)` | `void` |
| `void ClearUndo()` | `void` |
| `void DeleteColumns(int[] aTablePath, int aIndex, int aCount)` | `void` |
| `void DeleteRange(TsgcRichSelection aSelection)` | `void` |
| `void DeleteRows(int[] aTablePath, int aIndex, int aCount)` | `void` |
| `void DeleteTable(int[] aTablePath)` | `void` |
| `void Dispose()` | `void` |
| `void EndLoad()` | `void` |
| `void EndUpdate()` | `void` |
| `void Execute(TsgcRichOp aOp)` | `void` |
| `void InsertColumns(int[] aTablePath, int aIndex, int aCount)` | `void` |
| `void InsertFormattedText(TsgcRichPos aPos, string aText, int aCharFormat, int aLink)` | `void` |
| `void InsertFragment(TsgcRichPos aPos, TsgcRichFragment aFragment)` | `void` |
| `void InsertImage(TsgcRichPos aPos, int aImageId, double aWidth, double aHeight, string aAlt)` | `void` |
| `void InsertPageBreak(TsgcRichPos aPos)` | `void` |
| `void InsertRows(int[] aTablePath, int aIndex, int aCount)` | `void` |
| `int[] InsertTable(TsgcRichPos aPos, int aRows, int aCols)` | `int[]` |
| `void InsertText(TsgcRichPos aPos, string aText, bool aTyping)` | `void` |
| `void JoinParagraphs(int[] aPath)` | `void` |
| `void MergeCells(int[] aTablePath, int aRow1, int aCol1, int aRow2, int aCol2)` | `void` |
| `TsgcRichParaRange[] ParagraphRanges(TsgcRichSelection aSelection)` | `TsgcRichParaRange[]` |
| `void Redo()` | `void` |
| `void RemoveObserver(TsgcRichChangeEvent aEvent)` | `void` |
| `void SetCellProps(int[] aTablePath, int aRow1, int aCol1, int aRow2, int aCol2, TsgcRichCellProps aProps)` | `void` |
| `void SetCharFormat(TsgcRichSelection aSelection, TsgcRichCharFormat aFormat, TsgcRichCharFields aClear)` | `void` |
| `void SetColumnWidth(int[] aTablePath, int aIndex, TsgcRichWidthKind aKind, double aWidth)` | `void` |
| `void SetInlineProps(TsgcRichPos aPos, TsgcRichInlineProps aProps)` | `void` |
| `void SetLink(TsgcRichSelection aSelection, string aURL, string aTitle, string aTarget)` | `void` |
| `void SetLinkData(int aLinkId, string aURL, string aTitle, string aTarget)` | `void` |
| `void SetList(TsgcRichSelection aSelection, int aListId, int aLevel)` | `void` |
| `void SetParaFormat(TsgcRichSelection aSelection, TsgcRichParaFormat aFormat, TsgcRichParaFields aClear)` | `void` |
| `void SetProperties(TsgcRichDocumentProperties aProperties)` | `void` |
| `void SetRowProps(int[] aTablePath, int aRow, TsgcRichRowProps aProps)` | `void` |
| `void SetStyle(TsgcRichSelection aSelection, string aStyle)` | `void` |
| `void SetTableProps(int[] aTablePath, TsgcRichTableProps aProps)` | `void` |
| `void SplitCell(int[] aTablePath, int aRow, int aCol)` | `void` |
| `void SplitParagraph(TsgcRichPos aPos)` | `void` |
| `void Undo()` | `void` |

