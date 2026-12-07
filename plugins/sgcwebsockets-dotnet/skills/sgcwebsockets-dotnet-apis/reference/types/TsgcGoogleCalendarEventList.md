# TsgcGoogleCalendarEventList

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcQueueItemBase this[int aIndex] { get; }` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `string NextSyncToken { get; set; }` | `string` |
| `bool OwnObjects { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddEvent(TsgcGoogleCalendarEventItem aEvent)` | `void` |
| `void AddItem(TsgcQueueItemBase aItem)` | `void` |
| `void Clear()` | `void` |
| `bool DeleteItem(string aId)` | `bool` |
| `bool DeleteItem(int aIndex)` | `bool` |
| `TsgcGoogleCalendarEventItem Event(int aIndex)` | [TsgcGoogleCalendarEventItem](TsgcGoogleCalendarEventItem.md) |
| `TsgcGoogleCalendarEventItem GetEvent(string aId)` | [TsgcGoogleCalendarEventItem](TsgcGoogleCalendarEventItem.md) |
| `TsgcQueueItemBase GetItem(string aId)` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `TsgcQueueItemBase GetItem(int aIndex)` | [TsgcQueueItemBase](TsgcQueueItemBase.md) |
| `List<TsgcQueueItemBase> LockList()` | `List<TsgcQueueItemBase>` |
| `void SortByOrder(bool aAscending)` | `void` |
| `void UnlockList()` | `void` |

