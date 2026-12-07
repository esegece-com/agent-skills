# TsgcGridFormatRule

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `bool ApplyToRow { get; set; }` | `bool` |
| `uint BackColor { get; set; }` | `uint` |
| `TsgcGridBarAxis BarAxis { get; set; }` | `TsgcGridBarAxis` |
| `uint BarColor { get; set; }` | `uint` |
| `bool BarGradient { get; set; }` | `bool` |
| `uint BarNegativeColor { get; set; }` | `uint` |
| `bool Bold { get; set; }` | `bool` |
| `TsgcGridFormatRules Collection { get; }` | [TsgcGridFormatRules](TsgcGridFormatRules.md) |
| `string DisplayName { get; }` | `string` |
| `bool Enabled { get; set; }` | `bool` |
| `string FieldName { get; set; }` | `string` |
| `uint ForeColor { get; set; }` | `uint` |
| `TsgcGridFormatIcon Icon { get; set; }` | `TsgcGridFormatIcon` |
| `uint IconColor { get; set; }` | `uint` |
| `bool IconOnly { get; set; }` | `bool` |
| `int ImageIndex { get; set; }` | `int` |
| `int Index { get; set; }` | `int` |
| `bool Italic { get; set; }` | `bool` |
| `TsgcGridFormatRuleKind Kind { get; set; }` | `TsgcGridFormatRuleKind` |
| `uint MaxColor { get; set; }` | `uint` |
| `TsgcGridScaleValueType MaxType { get; set; }` | `TsgcGridScaleValueType` |
| `double MaxValue { get; set; }` | `double` |
| `uint MidColor { get; set; }` | `uint` |
| `TsgcGridScaleValueType MidType { get; set; }` | `TsgcGridScaleValueType` |
| `double MidValue { get; set; }` | `double` |
| `uint MinColor { get; set; }` | `uint` |
| `TsgcGridScaleValueType MinType { get; set; }` | `TsgcGridScaleValueType` |
| `double MinValue { get; set; }` | `double` |
| `TsgcGridFormatOperator Operator { get; set; }` | [TsgcGridFormatOperator](TsgcGridFormatOperator.md) |
| `double RangeMax { get; }` | `double` |
| `double RangeMid { get; }` | `double` |
| `double RangeMin { get; }` | `double` |
| `bool RangeValid { get; }` | `bool` |
| `bool ShowValue { get; set; }` | `bool` |
| `bool StopOnMatch { get; set; }` | `bool` |
| `bool StrikeOut { get; set; }` | `bool` |
| `bool Underline { get; set; }` | `bool` |
| `string Value { get; set; }` | `string` |
| `string Value2 { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `bool BarSpan(double aValue, out double aFrom, out double aTo, out double aAxis)` | `bool` |
| `bool Matches(object aValue, TsgcGridDataType aDataType)` | `bool` |
| `uint ScaleColor(double aValue)` | `uint` |

