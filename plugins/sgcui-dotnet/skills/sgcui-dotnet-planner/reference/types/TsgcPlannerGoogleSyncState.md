# TsgcPlannerGoogleSyncState

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string CalendarId { get; set; }` | `string` |
| `int Count { get; }` | `int` |
| `TsgcPlannerGoogleStateItem this[int aIndex] { get; }` | [TsgcPlannerGoogleStateItem](TsgcPlannerGoogleStateItem.md) |
| `string SyncToken { get; set; }` | `string` |
| `string TimeZone { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPlannerGoogleStateItem Add(string aLocalId)` | [TsgcPlannerGoogleStateItem](TsgcPlannerGoogleStateItem.md) |
| `void Clear()` | `void` |
| `TsgcPlannerGoogleStateItem FindByEventId(string aEventId)` | [TsgcPlannerGoogleStateItem](TsgcPlannerGoogleStateItem.md) |
| `TsgcPlannerGoogleStateItem FindByLocalId(string aLocalId)` | [TsgcPlannerGoogleStateItem](TsgcPlannerGoogleStateItem.md) |
| `bool FromJSON(string aJSON)` | `bool` |
| `bool LoadFromFile(string aFileName)` | `bool` |
| `bool LoadFromStream(Stream aStream)` | `bool` |
| `bool Remove(string aLocalId)` | `bool` |
| `string ResolveLocalId(string aEventId, string aPlannerId)` | `string` |
| `void SaveToFile(string aFileName)` | `void` |
| `void SaveToStream(Stream aStream)` | `void` |
| `string ToJSON()` | `string` |

