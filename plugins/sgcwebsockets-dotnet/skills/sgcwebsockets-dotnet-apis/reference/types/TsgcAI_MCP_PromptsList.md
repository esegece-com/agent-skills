# TsgcAI_MCP_PromptsList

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
| `void AddPrompt(TsgcAI_MCP_Prompt aPrompt)` | `void` |
| `TsgcAI_MCP_Prompt AddPrompt(string aName, string aDescription)` | [TsgcAI_MCP_Prompt](TsgcAI_MCP_Prompt.md) |
| `void Clear()` | `void` |
| `bool DeleteItem(string aId)` | `bool` |
| `bool DeleteItem(int aIndex)` | `bool` |
| `TsgcQueueItemBase GetItem(string aId)` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `TsgcQueueItemBase GetItem(int aIndex)` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `TsgcAI_MCP_Prompt GetPrompt(string aName)` | [TsgcAI_MCP_Prompt](TsgcAI_MCP_Prompt.md) |
| `List<TsgcQueueItemBase> LockList()` | `List<TsgcQueueItemBase>` |
| `bool RemovePrompt(string aName)` | `bool` |
| `void SortByOrder(bool aAscending)` | `void` |
| `void UnlockList()` | `void` |

