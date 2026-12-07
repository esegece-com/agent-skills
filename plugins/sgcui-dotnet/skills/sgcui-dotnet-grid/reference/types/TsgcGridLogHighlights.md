# TsgcGridLogHighlights

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcGridLogHighlight this[int Index] { get; set; }` | [TsgcGridLogHighlight](TsgcGridLogHighlight.md) |
| `object Owner { get; }` | `object` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcGridLogHighlight Add()` | [TsgcGridLogHighlight](TsgcGridLogHighlight.md) |
| `TsgcGridLogHighlight Add(string aText, uint aBackColor, uint aForeColor)` | [TsgcGridLogHighlight](TsgcGridLogHighlight.md) |
| `TsgcGridLogHighlight AddRegEx(string aPattern, uint aBackColor, uint aForeColor)` | [TsgcGridLogHighlight](TsgcGridLogHighlight.md) |
| `void Assign(TsgcGridLogHighlights Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void EndUpdate()` | `void` |
| `IEnumerator<TsgcGridLogHighlight> GetEnumerator()` | `IEnumerator<TsgcGridLogHighlight>` |
| `int IndexOf(TsgcGridLogHighlight aItem)` | `int` |

