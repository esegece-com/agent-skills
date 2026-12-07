# TsgcUIPresenceCustomUser

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIARGBBuffer AvatarImage { get; set; }` | [TsgcUIARGBBuffer](TsgcUIARGBBuffer.md) |
| `string AvatarUrl { get; set; }` | `string` |
| `TsgcUIPresenceUsers Collection { get; }` | [TsgcUIPresenceUsers](TsgcUIPresenceUsers.md) |
| `uint Color { get; set; }` | `uint` |
| `object Data { get; set; }` | `object` |
| `string Id { get; set; }` | `string` |
| `int Index { get; set; }` | `int` |
| `string Initials { get; set; }` | `string` |
| `DateTime LastSeen { get; set; }` | `DateTime` |
| `string Name { get; set; }` | `string` |
| `TsgcUIPresenceStatus Status { get; set; }` | [TsgcUIPresenceStatus](TsgcUIPresenceStatus.md) |
| `string StatusText { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcUIPresenceCustomUser aSource)` | `void` |
| `string DisplayInitials()` | `string` |
| `void Free()` | `void` |
| `TsgcUIPresenceModel Model()` | [TsgcUIPresenceModel](TsgcUIPresenceModel.md) |
| `void ReadJSON(TsgcUIJSONNode aNode, bool aMerge)` | `void` |
| `string StatusName()` | `string` |
| `void WriteJSON(TsgcUIJSONWriter aWriter)` | `void` |

