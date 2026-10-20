# TsgcPlannerGraphSync

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcPlannerGraphSync (unit sgcPlannerWS_Graph)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string AccessToken { get; set; }` | `string` |
| `bool Active { get; set; }` | `bool` |
| `int AutoSyncInterval { get; set; }` | `int` |
| `bool Busy { get; }` | `bool` |
| `string CalendarId { get; set; }` | `string` |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `TsgcPlannerGraphDirection Direction { get; set; }` | [TsgcPlannerGraphDirection](../types/TsgcPlannerGraphDirection.md) |
| `string ExcludeIdPrefix { get; set; }` | `string` |
| `DateTime LastSyncTime { get; }` | `DateTime` |
| `TsgcPlannerGraphConflictEvent OnConflict { get; set; }` | [TsgcPlannerGraphConflictEvent](../types/TsgcPlannerGraphConflictEvent.md) |
| `TsgcPlannerWSErrorEvent OnError { get; set; }` | [TsgcPlannerWSErrorEvent](../types/TsgcPlannerWSErrorEvent.md) |
| `TsgcPlannerGraphFilterItemEvent OnFilterItem { get; set; }` | [TsgcPlannerGraphFilterItemEvent](../types/TsgcPlannerGraphFilterItemEvent.md) |
| `TsgcPlannerGraphGetTokenEvent OnGetToken { get; set; }` | [TsgcPlannerGraphGetTokenEvent](../types/TsgcPlannerGraphGetTokenEvent.md) |
| `TsgcPlannerGraphSyncDoneEvent OnSyncDone { get; set; }` | [TsgcPlannerGraphSyncDoneEvent](../types/TsgcPlannerGraphSyncDoneEvent.md) |
| `TsgcPlannerGoogleSyncState State { get; }` | [TsgcPlannerGoogleSyncState](../types/TsgcPlannerGoogleSyncState.md) |
| `string StateFileName { get; set; }` | `string` |
| `int SyncFutureDays { get; set; }` | `int` |
| `int SyncPastDays { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `bool LoadStateFromStream(Stream aStream)` | `bool` |
| `void ResetState()` | `void` |
| `void SaveStateToStream(Stream aStream)` | `void` |
| `bool Sync()` | `bool` |
| `Task<bool> SyncAsync()` | `Task<bool>` |

