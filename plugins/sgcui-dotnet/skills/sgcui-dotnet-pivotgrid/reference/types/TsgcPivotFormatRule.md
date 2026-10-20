# TsgcPivotFormatRule

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

## Properties

| Property | Type |
| --- | --- |
| `uint BackColor { get; set; }` | `uint` |
| `bool Bold { get; set; }` | `bool` |
| `TsgcPivotFormatRules Collection { get; }` | [TsgcPivotFormatRules](TsgcPivotFormatRules.md) |
| `string DisplayName { get; }` | `string` |
| `bool Enabled { get; set; }` | `bool` |
| `uint ForeColor { get; set; }` | `uint` |
| `int Index { get; }` | `int` |
| `TsgcPivotFormatRuleKind Kind { get; set; }` | `TsgcPivotFormatRuleKind` |
| `uint MaxColor { get; set; }` | `uint` |
| `int Measure { get; set; }` | `int` |
| `uint MinColor { get; set; }` | `uint` |
| `TsgcPivotFilterOperator Operator { get; set; }` | `TsgcPivotFilterOperator` |
| `TsgcPivotFormatScopes Scope { get; set; }` | `TsgcPivotFormatScopes` |
| `bool StopOnMatch { get; set; }` | `bool` |
| `double Value { get; set; }` | `double` |
| `double Value2 { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `bool InScope(TsgcPivotItemKind aKind)` | `bool` |
| `bool Matches(double aValue)` | `bool` |
| `uint ScaleColor(double aValue, double aMin, double aMax)` | `uint` |

