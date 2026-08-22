# TsgcWSServerGroups

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Events

| Event | Handler |
| --- | --- |
| `OnClientAdded` | [TsgcWSServerGroupClientEvent](TsgcWSServerGroupClientEvent.md) |
| `OnClientRemoved` | [TsgcWSServerGroupClientEvent](TsgcWSServerGroupClientEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool Add(string aGroupName, TsgcWSConnection aConnection)` | `bool` |
| `void Broadcast(string aGroupMask, string aMessage)` | `void` |
| `void Remove(TsgcWSConnection aConnection)` | `void` |

