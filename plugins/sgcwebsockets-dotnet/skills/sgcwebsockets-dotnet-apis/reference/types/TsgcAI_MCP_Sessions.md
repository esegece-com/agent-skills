# TsgcAI_MCP_Sessions

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcQueueItemBase this[int aIndex] { get; }` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `bool OwnObjects { get; set; }` | `bool` |
| `int Timeout { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddItem(TsgcQueueItemBase aItem)` | `void` |
| `TsgcAI_MCP_Session AddSession(string aId)` | [TsgcAI_MCP_Session](TsgcAI_MCP_Session.md) |
| `void Clear()` | `void` |
| `bool DeleteItem(string aId)` | `bool` |
| `bool DeleteItem(int aIndex)` | `bool` |
| `TsgcQueueItemBase GetItem(string aId)` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `TsgcQueueItemBase GetItem(int aIndex)` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `TsgcAI_MCP_Session GetSession(string aId)` | [TsgcAI_MCP_Session](TsgcAI_MCP_Session.md) |
| `List<TsgcQueueItemBase> LockList()` | `List<TsgcQueueItemBase>` |
| `bool RemoveSession(string aId)` | `bool` |
| `void SortByOrder(bool aAscending)` | `void` |
| `void UnlockList()` | `void` |

