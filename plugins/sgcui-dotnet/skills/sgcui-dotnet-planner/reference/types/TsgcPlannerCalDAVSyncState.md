# TsgcPlannerCalDAVSyncState

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string CalendarURL { get; set; }` | `string` |
| `int Count { get; }` | `int` |
| `TsgcPlannerCalDAVStateItem this[int aIndex] { get; }` | [TsgcPlannerCalDAVStateItem](TsgcPlannerCalDAVStateItem.md) |
| `string SyncToken { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPlannerCalDAVStateItem Add(string aLocalId)` | [TsgcPlannerCalDAVStateItem](TsgcPlannerCalDAVStateItem.md) |
| `void Clear()` | `void` |
| `TsgcPlannerCalDAVStateItem FindByHref(string aHref)` | [TsgcPlannerCalDAVStateItem](TsgcPlannerCalDAVStateItem.md) |
| `TsgcPlannerCalDAVStateItem FindByLocalId(string aLocalId)` | [TsgcPlannerCalDAVStateItem](TsgcPlannerCalDAVStateItem.md) |
| `bool FromJSON(string aJSON)` | `bool` |
| `bool LoadFromFile(string aFileName)` | `bool` |
| `bool LoadFromStream(Stream aStream)` | `bool` |
| `bool Remove(string aLocalId)` | `bool` |
| `void SaveToFile(string aFileName)` | `void` |
| `void SaveToStream(Stream aStream)` | `void` |
| `string ToJSON()` | `string` |

