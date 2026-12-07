# TsgcUIJSONNode

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcUIJSONNode this[int aIndex] { get; }` | [TsgcUIJSONNode](TsgcUIJSONNode.md) |
| `TsgcUIJSONKind Kind { get; }` | [TsgcUIJSONKind](TsgcUIJSONKind.md) |
| `string Name { get; }` | `string` |
| `string Value { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcUIJSONNode Find(string aName)` | [TsgcUIJSONNode](TsgcUIJSONNode.md) |
| `bool IsScalar()` | `bool` |
| `TsgcUIJSONNode Items(int aIndex)` | [TsgcUIJSONNode](TsgcUIJSONNode.md) |
| `TsgcUIJSONNode Path(string aPath)` | [TsgcUIJSONNode](TsgcUIJSONNode.md) |

