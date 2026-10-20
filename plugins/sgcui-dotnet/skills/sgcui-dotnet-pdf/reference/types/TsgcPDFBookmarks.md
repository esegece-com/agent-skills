# TsgcPDFBookmarks

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `TsgcPDFBookmarkItem this[int AIndex] { get; }` | [TsgcPDFBookmarkItem](TsgcPDFBookmarkItem.md) |
| `int OutlinesObjectNumber { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPDFBookmarkItem Add(string ATitle, int APageIndex)` | [TsgcPDFBookmarkItem](TsgcPDFBookmarkItem.md) |
| `void Clear()` | `void` |
| `int Count()` | `int` |
| `TsgcPDFDictionary CreatePDFObjects(object AWriter, int[] APageRefs)` | [TsgcPDFDictionary](TsgcPDFDictionary.md) |
| `TsgcPDFBookmarkItem GetItem(int AIndex)` | [TsgcPDFBookmarkItem](TsgcPDFBookmarkItem.md) |
| `void LoadFromParser(TsgcPDFParser AParser, TsgcPDFDictionary ACatalog)` | `void` |
| `int TotalCount()` | `int` |

