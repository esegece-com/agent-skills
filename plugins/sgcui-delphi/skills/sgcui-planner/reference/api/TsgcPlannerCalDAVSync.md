# TsgcPlannerCalDAVSync

unit: sgcPlannerWS_CalDAV

Add `sgcPlannerWS_CalDAV` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` |
| `HTTPClient: TsgcHTTP1Client (read-only)` | `TsgcHTTP1Client` | `__property TsgcHTTP1Client * HTTPClient /* read-only */;` |
| `LastSyncTime: TDateTime (read-only)` | `TDateTime` | `__property System::TDateTime LastSyncTime /* read-only */;` |
| `State: TsgcPlannerCalDAVSyncState (read-only)` | [TsgcPlannerCalDAVSyncState](../types/TsgcPlannerCalDAVSyncState.md) | `__property TsgcPlannerCalDAVSyncState * State /* read-only */;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `AutoSyncInterval: Integer` | `Integer` | `__property int AutoSyncInterval;` |
| `BearerToken: string` | `string` | `__property UnicodeString BearerToken;` |
| `CalendarURL: string` | `string` | `__property UnicodeString CalendarURL;` |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` |
| `Direction: TsgcPlannerCalDAVDirection` | [TsgcPlannerCalDAVDirection](../types/TsgcPlannerCalDAVDirection.md) | `__property TsgcPlannerCalDAVDirection Direction;` |
| `ExcludeIdPrefix: string` | `string` | `__property UnicodeString ExcludeIdPrefix;` |
| `Password: string` | `string` | `__property UnicodeString Password;` |
| `RangeEnd: TDateTime` | `TDateTime` | `__property System::TDateTime RangeEnd;` |
| `RangeStart: TDateTime` | `TDateTime` | `__property System::TDateTime RangeStart;` |
| `StateFileName: string` | `string` | `__property UnicodeString StateFileName;` |
| `TLSOptions: TsgcHTTPTLS_Options` | `TsgcHTTPTLS_Options` | `__property TsgcHTTPTLS_Options * TLSOptions;` |
| `UserName: string` | `string` | `__property UnicodeString UserName;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnConflict: TsgcPlannerCalDAVConflictEvent` | [TsgcPlannerCalDAVConflictEvent](../types/TsgcPlannerCalDAVConflictEvent.md) | `__property TsgcPlannerCalDAVConflictEvent OnConflict;` |
| `OnError: TsgcPlannerWSErrorEvent` | [TsgcPlannerWSErrorEvent](../types/TsgcPlannerWSErrorEvent.md) | `__property TsgcPlannerWSErrorEvent OnError;` |
| `OnFilterItem: TsgcPlannerCalDAVFilterItemEvent` | [TsgcPlannerCalDAVFilterItemEvent](../types/TsgcPlannerCalDAVFilterItemEvent.md) | `__property TsgcPlannerCalDAVFilterItemEvent OnFilterItem;` |
| `OnSyncDone: TsgcPlannerCalDAVSyncDoneEvent` | [TsgcPlannerCalDAVSyncDoneEvent](../types/TsgcPlannerCalDAVSyncDoneEvent.md) | `__property TsgcPlannerCalDAVSyncDoneEvent OnSyncDone;` |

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

