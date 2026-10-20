# TsgcGridColumnFilter

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `bool Blanks { get; }` | `bool` |
| `TsgcGridColumn Column { get; }` | [TsgcGridColumn](TsgcGridColumn.md) |
| `TsgcGridFilterJoin Join { get; set; }` | [TsgcGridFilterJoin](TsgcGridFilterJoin.md) |
| `TsgcGridFilterOperator Operator1 { get; set; }` | [TsgcGridFilterOperator](TsgcGridFilterOperator.md) |
| `TsgcGridFilterOperator Operator2 { get; set; }` | [TsgcGridFilterOperator](TsgcGridFilterOperator.md) |
| `string Value1 { get; set; }` | `string` |
| `string Value2 { get; set; }` | `string` |
| `IReadOnlyList<string> Values { get; }` | `IReadOnlyList<string>` |
| `TsgcGridFilterValuesMode ValuesMode { get; }` | [TsgcGridFilterValuesMode](TsgcGridFilterValuesMode.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool Active()` | `bool` |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void EndUpdate()` | `void` |
| `void SetCondition(TsgcGridFilterOperator aOperator, string aValue)` | `void` |
| `void SetValues(TsgcGridFilterValuesMode aMode, IEnumerable<string> aValues, bool aBlanks)` | `void` |

