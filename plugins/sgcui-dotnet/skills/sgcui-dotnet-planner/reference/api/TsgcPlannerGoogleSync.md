# TsgcPlannerGoogleSync

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcPlannerGoogleSync (unit sgcPlannerWS_Google)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `int AutoSyncInterval { get; set; }` | `int` |
| `bool Busy { get; }` | `bool` |
| `string CalendarId { get; set; }` | `string` |
| `TsgcHTTP_Google_Cloud_Calendar_API_Client Client { get; set; }` | `TsgcHTTP_Google_Cloud_Calendar_API_Client` |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `TsgcPlannerGoogleDirection Direction { get; set; }` | [TsgcPlannerGoogleDirection](../types/TsgcPlannerGoogleDirection.md) |
| `string ExcludeIdPrefix { get; set; }` | `string` |
| `DateTime LastSyncTime { get; }` | `DateTime` |
| `TsgcPlannerGoogleConflictEvent OnConflict { get; set; }` | [TsgcPlannerGoogleConflictEvent](../types/TsgcPlannerGoogleConflictEvent.md) |
| `TsgcPlannerWSErrorEvent OnError { get; set; }` | [TsgcPlannerWSErrorEvent](../types/TsgcPlannerWSErrorEvent.md) |
| `TsgcPlannerGoogleFilterItemEvent OnFilterItem { get; set; }` | [TsgcPlannerGoogleFilterItemEvent](../types/TsgcPlannerGoogleFilterItemEvent.md) |
| `TsgcPlannerGoogleSyncDoneEvent OnSyncDone { get; set; }` | [TsgcPlannerGoogleSyncDoneEvent](../types/TsgcPlannerGoogleSyncDoneEvent.md) |
| `TsgcPlannerGoogleSyncState State { get; }` | [TsgcPlannerGoogleSyncState](../types/TsgcPlannerGoogleSyncState.md) |
| `string StateFileName { get; set; }` | `string` |
| `string TimeZone { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `bool LoadStateFromStream(Stream aStream)` | `bool` |
| `void ResetState()` | `void` |
| `void SaveStateToStream(Stream aStream)` | `void` |
| `bool Sync()` | `bool` |
| `Task<bool> SyncAsync()` | `Task<bool>` |

