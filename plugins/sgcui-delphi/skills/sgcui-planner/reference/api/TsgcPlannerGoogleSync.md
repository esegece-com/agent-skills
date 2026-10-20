# TsgcPlannerGoogleSync

unit: sgcPlannerWS_Google

Add `sgcPlannerWS_Google` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` |
| `LastSyncTime: TDateTime (read-only)` | `TDateTime` | `__property System::TDateTime LastSyncTime /* read-only */;` |
| `State: TsgcPlannerGoogleSyncState (read-only)` | [TsgcPlannerGoogleSyncState](../types/TsgcPlannerGoogleSyncState.md) | `__property TsgcPlannerGoogleSyncState * State /* read-only */;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `AutoSyncInterval: Integer` | `Integer` | `__property int AutoSyncInterval;` |
| `CalendarId: string` | `string` | `__property UnicodeString CalendarId;` |
| `Client: TsgcHTTPGoogleCloud_Calendar_Client` | `TsgcHTTPGoogleCloud_Calendar_Client` | `__property TsgcHTTPGoogleCloud_Calendar_Client * Client;` |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` |
| `Direction: TsgcPlannerGoogleDirection` | [TsgcPlannerGoogleDirection](../types/TsgcPlannerGoogleDirection.md) | `__property TsgcPlannerGoogleDirection Direction;` |
| `ExcludeIdPrefix: string` | `string` | `__property UnicodeString ExcludeIdPrefix;` |
| `StateFileName: string` | `string` | `__property UnicodeString StateFileName;` |
| `TimeZone: string` | `string` | `__property UnicodeString TimeZone;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnConflict: TsgcPlannerGoogleConflictEvent` | [TsgcPlannerGoogleConflictEvent](../types/TsgcPlannerGoogleConflictEvent.md) | `__property TsgcPlannerGoogleConflictEvent OnConflict;` |
| `OnError: TsgcPlannerWSErrorEvent` | [TsgcPlannerWSErrorEvent](../types/TsgcPlannerWSErrorEvent.md) | `__property TsgcPlannerWSErrorEvent OnError;` |
| `OnFilterItem: TsgcPlannerGoogleFilterItemEvent` | [TsgcPlannerGoogleFilterItemEvent](../types/TsgcPlannerGoogleFilterItemEvent.md) | `__property TsgcPlannerGoogleFilterItemEvent OnFilterItem;` |
| `OnSyncDone: TsgcPlannerGoogleSyncDoneEvent` | [TsgcPlannerGoogleSyncDoneEvent](../types/TsgcPlannerGoogleSyncDoneEvent.md) | `__property TsgcPlannerGoogleSyncDoneEvent OnSyncDone;` |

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

