# TsgcPDFBookmarkItem

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `bool Bold { get; set; }` | `bool` |
| `double ColorB { get; set; }` | `double` |
| `double ColorG { get; set; }` | `double` |
| `double ColorR { get; set; }` | `double` |
| `bool Italic { get; set; }` | `bool` |
| `double Left { get; set; }` | `double` |
| `bool Open { get; set; }` | `bool` |
| `int PageIndex { get; set; }` | `int` |
| `TsgcPDFBookmarkItem Parent { get; }` | [TsgcPDFBookmarkItem](TsgcPDFBookmarkItem.md) |
| `string Title { get; set; }` | `string` |
| `double Top { get; set; }` | `double` |
| `double Zoom { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPDFBookmarkItem AddChild(string ATitle, int APageIndex)` | [TsgcPDFBookmarkItem](TsgcPDFBookmarkItem.md) |
| `int ChildCount()` | `int` |
| `TsgcPDFBookmarkItem GetChild(int AIndex)` | [TsgcPDFBookmarkItem](TsgcPDFBookmarkItem.md) |
| `int TotalCount()` | `int` |

