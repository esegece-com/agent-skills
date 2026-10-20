# TsgcRichFlowLayout

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcRichBlockContainer Container { get; }` | [TsgcRichBlockContainer](TsgcRichBlockContainer.md) |
| `int Count { get; }` | `int` |
| `int Depth { get; }` | `int` |
| `int LiveCount { get; }` | `int` |
| `TsgcRichDocumentLayout Owner { get; }` | [TsgcRichDocumentLayout](TsgcRichDocumentLayout.md) |
| `double Width { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `double BlockHeight(int aIndex)` | `double` |
| `double BlockTop(int aIndex)` | `double` |
| `object Ensure(int aIndex)` | `object` |
| `void EnsureAll()` | `void` |
| `double Height()` | `double` |
| `int IndexAtY(double aY)` | `int` |
| `bool IsExact(int aIndex)` | `bool` |
| `object LayoutOf(int aIndex)` | `object` |
| `void Reset()` | `void` |
| `void SetWidth(double aWidth)` | `void` |
| `void Splice(int aIndex, int aRemoved, int aInserted)` | `void` |

