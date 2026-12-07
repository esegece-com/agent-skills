# TsgcAI_MCP_ResourcesList

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcQueueItemBase this[int aIndex] { get; }` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `bool OwnObjects { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddItem(TsgcQueueItemBase aItem)` | `void` |
| `void AddResource(TsgcAI_MCP_Resource aResource)` | `void` |
| `TsgcAI_MCP_Resource AddResource(string aUri, string aName, string aTitle, string aDescription, string aMimeType)` | [TsgcAI_MCP_Resource](TsgcAI_MCP_Resource.md) |
| `void Clear()` | `void` |
| `bool DeleteItem(string aId)` | `bool` |
| `bool DeleteItem(int aIndex)` | `bool` |
| `TsgcQueueItemBase GetItem(string aId)` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `TsgcQueueItemBase GetItem(int aIndex)` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `TsgcAI_MCP_Resource GetResource(string aName)` | [TsgcAI_MCP_Resource](TsgcAI_MCP_Resource.md) |
| `List<TsgcQueueItemBase> LockList()` | `List<TsgcQueueItemBase>` |
| `bool RemoveResource(string aName)` | `bool` |
| `void SortByOrder(bool aAscending)` | `void` |
| `void UnlockList()` | `void` |

