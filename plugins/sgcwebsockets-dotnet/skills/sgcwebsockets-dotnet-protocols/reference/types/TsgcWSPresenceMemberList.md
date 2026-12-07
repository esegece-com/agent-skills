# TsgcWSPresenceMemberList

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcThreadListType ListType { get; set; }` | `TsgcThreadListType` |
| `TsgcWSPresenceMember this[int Index] { get; }` | [TsgcWSPresenceMember](TsgcWSPresenceMember.md) |
| `bool OwnObjects { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddKey(TsgcWSPresenceMember aItem, string aKey)` | `void` |
| `void AddMember(TsgcWSPresenceMember aMember)` | `void` |
| `void Clear()` | `void` |
| `void DeleteKey(int aIndex, string aKey)` | `void` |
| `bool DeleteMember(string aID)` | `bool` |
| `TsgcWSPresenceMember GetMember(string aID)` | [TsgcWSPresenceMember](TsgcWSPresenceMember.md) |
| `TsgcWSPresenceMember GetValue(string aKey)` | [TsgcWSPresenceMember](TsgcWSPresenceMember.md) |
| `List<TsgcWSPresenceMember> LockList()` | `List<TsgcWSPresenceMember>` |
| `void UnlockList()` | `void` |

