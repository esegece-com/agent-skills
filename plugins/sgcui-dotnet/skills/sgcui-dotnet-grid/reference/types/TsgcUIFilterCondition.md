# TsgcUIFilterCondition

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `string FieldName { get; set; }` | `string` |
| `TsgcUIFilter Filter { get; }` | [TsgcUIFilter](TsgcUIFilter.md) |
| `int Id { get; }` | `int` |
| `TsgcUIFilterOperator Operator { get; set; }` | [TsgcUIFilterOperator](TsgcUIFilterOperator.md) |
| `TsgcUIFilterGroup Parent { get; }` | [TsgcUIFilterGroup](TsgcUIFilterGroup.md) |
| `string Value { get; set; }` | `string` |
| `string Value2 { get; set; }` | `string` |
| `IList<string> Values { get; }` | `IList<string>` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcUIFilterNode aSource)` | `void` |
| `int Index()` | `int` |
| `int Level()` | `int` |

