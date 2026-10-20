# TsgcRichBlockContainer

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcRichTableCell Cell { get; }` | `TsgcRichTableCell` |
| `int Count { get; }` | `int` |
| `TsgcRichDocument Document { get; }` | [TsgcRichDocument](TsgcRichDocument.md) |
| `TsgcRichBlock this[int aIndex] { get; }` | [TsgcRichBlock](TsgcRichBlock.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcRichPageBreak AddPageBreak()` | `TsgcRichPageBreak` |
| `TsgcRichParagraph AddParagraph(string aStyle)` | [TsgcRichParagraph](TsgcRichParagraph.md) |
| `TsgcRichTable AddTable(int aRows, int aCols)` | [TsgcRichTable](TsgcRichTable.md) |
| `void Clear()` | `void` |
| `void DeleteBlock(int aIndex)` | `void` |
| `TsgcRichBlock ExtractBlock(int aIndex)` | [TsgcRichBlock](TsgcRichBlock.md) |
| `int IndexOf(TsgcRichBlock aBlock)` | `int` |
| `void InsertBlock(int aIndex, TsgcRichBlock aBlock)` | `void` |

