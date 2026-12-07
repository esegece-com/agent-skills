# TsgcUIFilter

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIFilterFields Fields { get; set; }` | [TsgcUIFilterFields](TsgcUIFilterFields.md) |
| `string JSON { get; set; }` | `string` |
| `TsgcUIFilterGroup Root { get; }` | [TsgcUIFilterGroup](TsgcUIFilterGroup.md) |
| `uint Version { get; }` | `uint` |

## Events

| Event | Handler |
| --- | --- |
| `Changed` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `string AsText()` | `string` |
| `void Assign(TsgcUIFilter aSource)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcUIFilterNode FindNode(int aId)` | [TsgcUIFilterNode](TsgcUIFilterNode.md) |
| `bool IsEmpty()` | `bool` |
| `bool LoadFromJSON(string aJSON, out string aError)` | `bool` |
| `TsgcUIFilterErrorKind NodeError(TsgcUIFilterNode aNode)` | [TsgcUIFilterErrorKind](TsgcUIFilterErrorKind.md) |
| `string SaveToJSON()` | `string` |
| `string ToText(CultureInfo aCulture)` | `string` |
| `bool Validate(IList<string> aErrors)` | `bool` |

