# TsgcCodeColors

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `uint Background { get; set; }` | `uint` |
| `uint BracketFill { get; set; }` | `uint` |
| `uint BracketFrame { get; set; }` | `uint` |
| `uint Caret { get; set; }` | `uint` |
| `uint CurrentLine { get; set; }` | `uint` |
| `uint FindCurrent { get; set; }` | `uint` |
| `uint FindMatch { get; set; }` | `uint` |
| `uint FoldEllipsis { get; set; }` | `uint` |
| `uint FoldMarker { get; set; }` | `uint` |
| `uint Gutter { get; set; }` | `uint` |
| `uint GutterCurrentText { get; set; }` | `uint` |
| `uint GutterDivider { get; set; }` | `uint` |
| `uint GutterText { get; set; }` | `uint` |
| `bool HighContrast { get; set; }` | `bool` |
| `TsgcCodeStyle this[TsgcCodeTokenKind aKind] { get; set; }` | [TsgcCodeStyle](TsgcCodeStyle.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `uint Selection { get; set; }` | `uint` |
| `uint SelectionInactive { get; set; }` | `uint` |
| `uint SelectionText { get; set; }` | `uint` |
| `uint Text { get; set; }` | `uint` |
| `uint Whitespace { get; set; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcCodeColors aSource)` | `void` |
| `void LoadTheme(TsgcUITheme aTheme)` | `void` |

