# TsgcWSServerGroups

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcWSServerGroupItem this[string aName] { get; }` | [TsgcWSServerGroupItem](TsgcWSServerGroupItem.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnClientAdded` | [TsgcWSServerGroupClientAddedEvent](TsgcWSServerGroupClientAddedEvent.md) |
| `OnClientRemoved` | [TsgcWSServerGroupClientRemovedEvent](TsgcWSServerGroupClientRemovedEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool Add(string aGroupName, TsgcWSConnection aConnection)` | `bool` |
| `void BroadCast(string aGroupMask, string aMessage)` | `void` |
| `void Clear()` | `void` |
| `bool Contains(string aGroupName, TsgcWSConnection aConnection)` | `bool` |
| `void Remove(TsgcWSConnection aConnection)` | `void` |

