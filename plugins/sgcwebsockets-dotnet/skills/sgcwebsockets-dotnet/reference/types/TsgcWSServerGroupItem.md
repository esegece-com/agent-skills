# TsgcWSServerGroupItem

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSServerGroups_Clients Clients { get; }` | `TsgcWSServerGroups_Clients` |
| `int Count { get; }` | `int` |
| `string ID { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnClientAdded` | [TsgcWSServerGroupClientAddedEvent](TsgcWSServerGroupClientAddedEvent.md) |
| `OnClientRemoved` | [TsgcWSServerGroupClientRemovedEvent](TsgcWSServerGroupClientRemovedEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool Add(TsgcWSConnection aConnection)` | `bool` |
| `void BroadCast(string aMessage)` | `void` |
| `bool Remove(TsgcWSConnection aConnection)` | `bool` |

