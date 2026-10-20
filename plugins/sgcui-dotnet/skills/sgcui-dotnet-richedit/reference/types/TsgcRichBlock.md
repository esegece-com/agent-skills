# TsgcRichBlock

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `TsgcRichDocument Document { get; }` | [TsgcRichDocument](TsgcRichDocument.md) |
| `int Index { get; }` | `int` |
| `TsgcRichBlockKind Kind { get; }` | `TsgcRichBlockKind` |
| `TsgcRichBlockContainer Parent { get; }` | [TsgcRichBlockContainer](TsgcRichBlockContainer.md) |
| `int Version { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcRichBlock Clone()` | [TsgcRichBlock](TsgcRichBlock.md) |
| `int Depth()` | `int` |
| `void Dispose()` | `void` |
| `TsgcRichTableCell ParentCell()` | `TsgcRichTableCell` |
| `TsgcRichTable ParentTable()` | [TsgcRichTable](TsgcRichTable.md) |
| `int[] Path()` | `int[]` |
| `void Touch()` | `void` |

