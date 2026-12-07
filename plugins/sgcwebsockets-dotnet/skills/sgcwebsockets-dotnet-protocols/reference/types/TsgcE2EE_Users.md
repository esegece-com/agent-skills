# TsgcE2EE_Users

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcE2EE_User AddUser(string aUserId, string aPublicKey, TsgcWSConnection aConnection)` | `TsgcE2EE_User` |
| `string AsJSONList()` | `string` |
| `TsgcE2EE_User GetUser(string aUserId)` | `TsgcE2EE_User` |
| `TsgcE2EE_User GetUser(TsgcWSConnection aConnection)` | `TsgcE2EE_User` |
| `void ReadJSONList(string aValue)` | `void` |
| `bool RemoveUser(string aUserId)` | `bool` |
| `bool RemoveUser(TsgcWSConnection aConnection)` | `bool` |

