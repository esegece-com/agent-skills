# TsgcPlannerCalDAVSync

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcPlannerCalDAVSync (unit sgcPlannerWS_CalDAV)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `int AutoSyncInterval { get; set; }` | `int` |
| `string BearerToken { get; set; }` | `string` |
| `bool Busy { get; }` | `bool` |
| `string CalendarURL { get; set; }` | `string` |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `TsgcPlannerCalDAVDirection Direction { get; set; }` | [TsgcPlannerCalDAVDirection](../types/TsgcPlannerCalDAVDirection.md) |
| `string ExcludeIdPrefix { get; set; }` | `string` |
| `TsgcHTTP1Client HTTPClient { get; }` | `TsgcHTTP1Client` |
| `DateTime LastSyncTime { get; }` | `DateTime` |
| `TsgcPlannerCalDAVConflictEvent OnConflict { get; set; }` | [TsgcPlannerCalDAVConflictEvent](../types/TsgcPlannerCalDAVConflictEvent.md) |
| `TsgcPlannerWSErrorEvent OnError { get; set; }` | [TsgcPlannerWSErrorEvent](../types/TsgcPlannerWSErrorEvent.md) |
| `TsgcPlannerCalDAVFilterItemEvent OnFilterItem { get; set; }` | [TsgcPlannerCalDAVFilterItemEvent](../types/TsgcPlannerCalDAVFilterItemEvent.md) |
| `TsgcPlannerCalDAVSyncDoneEvent OnSyncDone { get; set; }` | [TsgcPlannerCalDAVSyncDoneEvent](../types/TsgcPlannerCalDAVSyncDoneEvent.md) |
| `string Password { get; set; }` | `string` |
| `DateTime RangeEnd { get; set; }` | `DateTime` |
| `DateTime RangeStart { get; set; }` | `DateTime` |
| `TsgcPlannerCalDAVSyncState State { get; }` | [TsgcPlannerCalDAVSyncState](../types/TsgcPlannerCalDAVSyncState.md) |
| `string StateFileName { get; set; }` | `string` |
| `TsgcHTTPTLS_Options TLSOptions { get; set; }` | `TsgcHTTPTLS_Options` |
| `string UserName { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `bool LoadStateFromStream(Stream aStream)` | `bool` |
| `void ResetState()` | `void` |
| `void SaveStateToStream(Stream aStream)` | `void` |
| `bool Sync()` | `bool` |
| `Task<bool> SyncAsync()` | `Task<bool>` |

