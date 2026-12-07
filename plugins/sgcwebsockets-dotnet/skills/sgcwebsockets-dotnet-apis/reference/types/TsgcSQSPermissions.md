# TsgcSQSPermissions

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
| `void AddSQSPermission(string aActionName, string aAWSAccountId)` | `void` |
| `void AddSQSPermission(TsgcAWSSQSActionName aActionName, string aAWSAccountId)` | `void` |
| `void Clear()` | `void` |
| `bool DeleteItem(string aId)` | `bool` |
| `bool DeleteItem(int aIndex)` | `bool` |
| `TsgcQueueItemBase GetItem(string aId)` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `TsgcQueueItemBase GetItem(int aIndex)` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `List<TsgcQueueItemBase> LockList()` | `List<TsgcQueueItemBase>` |
| `void SortByOrder(bool aAscending)` | `void` |
| `void UnlockList()` | `void` |

