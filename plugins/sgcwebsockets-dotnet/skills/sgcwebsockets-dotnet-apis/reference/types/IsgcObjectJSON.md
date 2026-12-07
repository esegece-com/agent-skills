# IsgcObjectJSON

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `IsgcJSON JSONObject { get; set; }` | [IsgcJSON](IsgcJSON.md) |
| `TsgcJSONtype JSONType { get; set; }` | `TsgcJSONtype` |
| `string Name { get; set; }` | `string` |
| `object Value { get; set; }` | `object` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `int GetCount()` | `int` |
| `IsgcObjectJSON GetItem(int i)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `IsgcJSON GetJSONObject()` | [IsgcJSON](IsgcJSON.md) |
| `TsgcJSONtype GetJSONType()` | `TsgcJSONtype` |
| `string GetName()` | `string` |
| `IsgcObjectJSON GetNode(string aName)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `object GetValue()` | `object` |
| `IsgcObjectJSON Item(int i)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `IsgcObjectJSON Node(string aName)` | [IsgcObjectJSON](IsgcObjectJSON.md) |
| `void SetItem(int i, IsgcObjectJSON aValue)` | `void` |
| `void SetJSONObject(IsgcJSON Value)` | `void` |
| `void SetJSONType(TsgcJSONtype Value)` | `void` |
| `void SetName_(string Value)` | `void` |
| `void SetNode(string aName, IsgcObjectJSON aValue)` | `void` |
| `void SetValue(object Value)` | `void` |

