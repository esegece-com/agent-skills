# TsgcRichParagraph

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcRichDocument Document { get; }` | [TsgcRichDocument](TsgcRichDocument.md) |
| `int Index { get; }` | `int` |
| `int InlineCount { get; }` | `int` |
| `TsgcRichBlockKind Kind { get; }` | `TsgcRichBlockKind` |
| `int Length { get; }` | `int` |
| `int ListId { get; }` | `int` |
| `int ListLevel { get; }` | `int` |
| `string ListMarker { get; }` | `string` |
| `int ListNumber { get; }` | `int` |
| `int MarkFormat { get; set; }` | `int` |
| `int ParaFormat { get; set; }` | `int` |
| `TsgcRichBlockContainer Parent { get; }` | [TsgcRichBlockContainer](TsgcRichBlockContainer.md) |
| `int RunCount { get; }` | `int` |
| `string Style { get; set; }` | `string` |
| `string Text { get; }` | `string` |
| `int Version { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Append(TsgcRichParagraph aSource)` | `void` |
| `TsgcRichInline AppendImage(int aImageId, double aWidth, double aHeight, string aAlt, int aCharFormat)` | `TsgcRichInline` |
| `void AppendText(string aText, int aCharFormat, int aLink)` | `void` |
| `int CharFormatAt(int aOffset)` | `int` |
| `TsgcRichBlock Clone()` | [TsgcRichBlock](TsgcRichBlock.md) |
| `void DeleteText(int aOffset, int aLength)` | `void` |
| `int Depth()` | `int` |
| `void Dispose()` | `void` |
| `TsgcRichInline GetInline(int aIndex)` | `TsgcRichInline` |
| `TsgcRichRun GetRun(int aIndex)` | `TsgcRichRun` |
| `TsgcRichInline InlineAt(int aOffset)` | `TsgcRichInline` |
| `int InlineIndexAt(int aOffset)` | `int` |
| `void InsertInline(int aOffset, TsgcRichInline aInline, int aCharFormat, int aLink)` | `void` |
| `void InsertText(int aOffset, string aText, int aCharFormat, int aLink)` | `void` |
| `TsgcRichTableCell ParentCell()` | `TsgcRichTableCell` |
| `TsgcRichTable ParentTable()` | [TsgcRichTable](TsgcRichTable.md) |
| `int[] Path()` | `int[]` |
| `int RunAt(int aOffset, bool aUpstream)` | `int` |
| `void SetCharFormat(int aStart, int aLength, int aCharFormat)` | `void` |
| `void SetLink(int aStart, int aLength, int aLink)` | `void` |
| `void SetList(int aListId, int aLevel)` | `void` |
| `TsgcRichParagraph Split(int aOffset)` | [TsgcRichParagraph](TsgcRichParagraph.md) |
| `void Touch()` | `void` |

