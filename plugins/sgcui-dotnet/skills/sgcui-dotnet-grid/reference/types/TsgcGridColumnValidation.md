# TsgcGridColumnValidation

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; }` | `bool` |
| `TsgcGridColumn Column { get; }` | [TsgcGridColumn](TsgcGridColumn.md) |
| `string EditMask { get; set; }` | `string` |
| `string ErrorText { get; set; }` | `string` |
| `string MaxValue { get; set; }` | `string` |
| `string MinValue { get; set; }` | `string` |
| `string Pattern { get; set; }` | `string` |
| `bool Required { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `bool Check(object aValue, string aText, TsgcGridFormatSettings aFormatSettings, out string aMessage)` | `bool` |
| `string ToString()` | `string` |

