# TsgcPivotFormatRules

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcPivotFormatRule this[int Index] { get; set; }` | [TsgcPivotFormatRule](TsgcPivotFormatRule.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object Owner { get; }` | `object` |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPivotFormatRule Add()` | [TsgcPivotFormatRule](TsgcPivotFormatRule.md) |
| `void Assign(TsgcPivotFormatRules Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void EndUpdate()` | `void` |
| `bool Evaluate(int aMeasure, double aValue, TsgcPivotItemKind aKind, double aMin, double aMax, ref uint aBack, ref uint aFore, ref bool aBold)` | `bool` |
| `bool Evaluate(int aMeasure, double aValue, TsgcPivotItemKind aKind, double aMin, double aMax, ref uint aBack, ref uint aFore, ref bool aBold, ref TsgcPivotFormatRule aBar, ref TsgcPivotFormatRule aIcon)` | `bool` |
| `bool HasGraphics()` | `bool` |
| `int IndexOf(TsgcPivotFormatRule aItem)` | `int` |

