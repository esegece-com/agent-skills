# TsgcGridFormatRule

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `bool ApplyToRow { get; set; }` | `bool` |
| `uint BackColor { get; set; }` | `uint` |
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
| `TsgcGridFormatOperator Operator { get; set; }` | [TsgcGridFormatOperator](TsgcGridFormatOperator.md) |
| `bool StopOnMatch { get; set; }` | `bool` |
| `bool StrikeOut { get; set; }` | `bool` |
| `bool Underline { get; set; }` | `bool` |
| `string Value { get; set; }` | `string` |
| `string Value2 { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `bool Matches(object aValue, TsgcGridDataType aDataType)` | `bool` |

