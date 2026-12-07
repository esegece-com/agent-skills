# TsgcAI_MCP_ToolsList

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
| `void AddTool(TsgcAI_MCP_Tool aTool)` | `void` |
| `TsgcAI_MCP_Tool AddTool(string aName, string aDescription)` | [TsgcAI_MCP_Tool](TsgcAI_MCP_Tool.md) |
| `void Clear()` | `void` |
| `bool DeleteItem(string aId)` | `bool` |
| `bool DeleteItem(int aIndex)` | `bool` |
| `TsgcQueueItemBase GetItem(string aId)` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `TsgcQueueItemBase GetItem(int aIndex)` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `TsgcAI_MCP_Tool GetTool(string aName)` | [TsgcAI_MCP_Tool](TsgcAI_MCP_Tool.md) |
| `List<TsgcQueueItemBase> LockList()` | `List<TsgcQueueItemBase>` |
| `bool RemoveTool(string aName)` | `bool` |
| `void SortByOrder(bool aAscending)` | `void` |
| `void UnlockList()` | `void` |

