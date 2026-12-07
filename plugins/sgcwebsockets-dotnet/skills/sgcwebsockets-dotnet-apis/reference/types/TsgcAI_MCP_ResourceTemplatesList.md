# TsgcAI_MCP_ResourceTemplatesList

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
| `void AddResourceTemplate(TsgcAI_MCP_ResourceTemplate aResourceTemplate)` | `void` |
| `TsgcAI_MCP_ResourceTemplate AddResourceTemplate(string aUriTemplate, string aName, string aTitle, string aDescription, string aMimeType)` | [TsgcAI_MCP_ResourceTemplate](TsgcAI_MCP_ResourceTemplate.md) |
| `void Clear()` | `void` |
| `bool DeleteItem(string aId)` | `bool` |
| `bool DeleteItem(int aIndex)` | `bool` |
| `TsgcQueueItemBase GetItem(string aId)` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `TsgcQueueItemBase GetItem(int aIndex)` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `TsgcAI_MCP_ResourceTemplate GetResourceTemplate(string aName)` | [TsgcAI_MCP_ResourceTemplate](TsgcAI_MCP_ResourceTemplate.md) |
| `List<TsgcQueueItemBase> LockList()` | `List<TsgcQueueItemBase>` |
| `bool RemoveResourceTemplate(string aName)` | `bool` |
| `void SortByOrder(bool aAscending)` | `void` |
| `void UnlockList()` | `void` |

