# TsgcPivotFormatRule

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

## Properties

| Property | Type |
| --- | --- |
| `uint BackColor { get; set; }` | `uint` |
| `TsgcPivotBarAxis BarAxis { get; set; }` | `TsgcPivotBarAxis` |
| `uint BarBorderColor { get; set; }` | `uint` |
| `uint BarColor { get; set; }` | `uint` |
| `bool BarGradient { get; set; }` | `bool` |
| `TsgcPivotBarValueType BarMaxType { get; set; }` | `TsgcPivotBarValueType` |
| `double BarMaxValue { get; set; }` | `double` |
| `TsgcPivotBarValueType BarMinType { get; set; }` | `TsgcPivotBarValueType` |
| `double BarMinValue { get; set; }` | `double` |
| `uint BarNegativeColor { get; set; }` | `uint` |
| `bool Bold { get; set; }` | `bool` |
| `TsgcPivotFormatRules Collection { get; }` | [TsgcPivotFormatRules](TsgcPivotFormatRules.md) |
| `string DisplayName { get; }` | `string` |
| `bool Enabled { get; set; }` | `bool` |
| `uint ForeColor { get; set; }` | `uint` |
| `bool IconReverse { get; set; }` | `bool` |
| `TsgcPivotIconSet IconSet { get; set; }` | `TsgcPivotIconSet` |
| `string IconThresholds { get; set; }` | `string` |
| `TsgcPivotIconValueType IconValueType { get; set; }` | `TsgcPivotIconValueType` |
| `int Index { get; }` | `int` |
| `TsgcPivotFormatRuleKind Kind { get; set; }` | `TsgcPivotFormatRuleKind` |
| `uint MaxColor { get; set; }` | `uint` |
| `int Measure { get; set; }` | `int` |
| `uint MinColor { get; set; }` | `uint` |
| `TsgcPivotFilterOperator Operator { get; set; }` | `TsgcPivotFilterOperator` |
| `TsgcPivotFormatScopes Scope { get; set; }` | `TsgcPivotFormatScopes` |
| `bool ShowValue { get; set; }` | `bool` |
| `bool StopOnMatch { get; set; }` | `bool` |
| `double Value { get; set; }` | `double` |
| `double Value2 { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `bool BarRange(double[] aSorted, out double aMin, out double aMax)` | `bool` |
| `bool BarSpan(double aValue, double aMin, double aMax, out double aFrom, out double aTo, out double aAxis)` | `bool` |
| `int IconCount()` | `int` |
| `int IconIndex(double aValue, double[] aSorted)` | `int` |
| `double IconThreshold(int aIndex, double[] aSorted)` | `double` |
| `bool InScope(TsgcPivotItemKind aKind)` | `bool` |
| `bool Matches(double aValue)` | `bool` |
| `uint ScaleColor(double aValue, double aMin, double aMax)` | `uint` |

