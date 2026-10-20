# TsgcPlannerGraphSync

unit: sgcPlannerWS_Graph

Add `sgcPlannerWS_Graph` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `AccessToken: string` | `string` | `__property UnicodeString AccessToken;` |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` |
| `LastSyncTime: TDateTime (read-only)` | `TDateTime` | `__property System::TDateTime LastSyncTime /* read-only */;` |
| `State: TsgcPlannerGoogleSyncState (read-only)` | [TsgcPlannerGoogleSyncState](../types/TsgcPlannerGoogleSyncState.md) | `__property TsgcPlannerGoogleSyncState * State /* read-only */;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `AutoSyncInterval: Integer` | `Integer` | `__property int AutoSyncInterval;` |
| `CalendarId: string` | `string` | `__property UnicodeString CalendarId;` |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` |
| `Direction: TsgcPlannerGraphDirection` | [TsgcPlannerGraphDirection](../types/TsgcPlannerGraphDirection.md) | `__property TsgcPlannerGraphDirection Direction;` |
| `ExcludeIdPrefix: string` | `string` | `__property UnicodeString ExcludeIdPrefix;` |
| `StateFileName: string` | `string` | `__property UnicodeString StateFileName;` |
| `SyncFutureDays: Integer` | `Integer` | `__property int SyncFutureDays;` |
| `SyncPastDays: Integer` | `Integer` | `__property int SyncPastDays;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnConflict: TsgcPlannerGraphConflictEvent` | [TsgcPlannerGraphConflictEvent](../types/TsgcPlannerGraphConflictEvent.md) | `__property TsgcPlannerGraphConflictEvent OnConflict;` |
| `OnError: TsgcPlannerWSErrorEvent` | [TsgcPlannerWSErrorEvent](../types/TsgcPlannerWSErrorEvent.md) | `__property TsgcPlannerWSErrorEvent OnError;` |
| `OnFilterItem: TsgcPlannerGraphFilterItemEvent` | [TsgcPlannerGraphFilterItemEvent](../types/TsgcPlannerGraphFilterItemEvent.md) | `__property TsgcPlannerGraphFilterItemEvent OnFilterItem;` |
| `OnGetToken: TsgcPlannerGraphGetTokenEvent` | [TsgcPlannerGraphGetTokenEvent](../types/TsgcPlannerGraphGetTokenEvent.md) | `__property TsgcPlannerGraphGetTokenEvent OnGetToken;` |
| `OnSyncDone: TsgcPlannerGraphSyncDoneEvent` | [TsgcPlannerGraphSyncDoneEvent](../types/TsgcPlannerGraphSyncDoneEvent.md) | `__property TsgcPlannerGraphSyncDoneEvent OnSyncDone;` |

## Methods

Delphi

```pascal
function Sync: Boolean;
function SyncAsync: Boolean;
procedure ResetState;
procedure SaveStateToStream(aStream: TStream);
function LoadStateFromStream(aStream: TStream): Boolean;
```

C++Builder

```cpp
bool __fastcall Sync();
bool __fastcall SyncAsync();
void __fastcall ResetState();
void __fastcall SaveStateToStream(TStream * aStream);
bool __fastcall LoadStateFromStream(TStream * aStream);
```

