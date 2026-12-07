# TsgcGridLogHighlight

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `uint BackColor { get; set; }` | `uint` |
| `bool Bold { get; set; }` | `bool` |
| `bool CaseSensitive { get; set; }` | `bool` |
| `TsgcGridLogHighlights Collection { get; }` | [TsgcGridLogHighlights](TsgcGridLogHighlights.md) |
| `string DisplayName { get; }` | `string` |
| `bool Enabled { get; set; }` | `bool` |
| `TsgcGridLogField Field { get; set; }` | `TsgcGridLogField` |
| `uint ForeColor { get; set; }` | `uint` |
| `int Index { get; }` | `int` |
| `bool RegEx { get; set; }` | `bool` |
| `string Text { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `bool Matches(TsgcGridLogEntry aEntry)` | `bool` |
| `bool Valid()` | `bool` |

