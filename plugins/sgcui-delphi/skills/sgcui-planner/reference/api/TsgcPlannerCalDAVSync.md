# TsgcPlannerCalDAVSync

unit: sgcPlannerWS_CalDAV

Add `sgcPlannerWS_CalDAV` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlannerWS_CalDAV

**TsgcPlannerCalDAVSync** keeps the items of a TsgcPlannerData in two-way sync with one CalDAV calendar collection (RFC 4791), such as a calendar of Nextcloud, iCloud, Fastmail, Radicale or any other CalDAV server. It sends its requests with the HTTP client of sgcWebSockets and reads and writes the events as iCalendar with TsgcPlannerICalendar. It is part of the sgcPlannerWS bridge package (Registered edition, SGC_PLANNER_ADVANCED). See CalDAV sync for the calendar URLs of the common servers and a walkthrough of the demo.

- With a stored sync token, a `REPORT sync-collection` (RFC 6578) returns the changed and the removed resources. An invalid token (403, 409 or 410) falls back to a full listing.
- A full listing reads the sync token of the collection (`PROPFIND`, Depth 0) and lists the ETags of every VEVENT resource (`REPORT calendar-query`, Depth 1, with the time range of RangeStart and RangeEnd when set).
- Resources whose ETag differs from the stored one are read with `REPORT calendar-multiget` and applied to Data in the main thread.
- The local changes, found by fingerprint, are pushed: `PUT` with `If-None-Match: *` for a new resource, `PUT` with `If-Match` for a changed one and `DELETE` with `If-Match`.
- Any HTTP or transport error other than the ones below stops the run, keeps the sync token and fires OnError.

### Mapping

Each calendar object resource holds one UID. The item whose Id is the UID is the series (or the single event), and the items whose RecurrenceParentId is the UID are its modified occurrences. They travel together in one iCalendar body, so the field mapping is the one of iCalendar, the X-SGC-* properties included: Title, Notes, Start, Finish, AllDay, Tags, Status, the recurrence fields, the item TimeZone as a TZID and ReminderMinutes as a DISPLAY VALARM. Recurring events keep their RRULE, unlike the Outlook bridge.

### ETags and conflicts

- The state keeps, for each UID, the href and the ETag of the resource and the fingerprint of the body as last synced. Every write is conditional on that ETag, so a write never overwrites a change made by another client.
- A `412 Precondition Failed` counts as a conflict and leaves the item for the next sync, which reads the new version first.
- A resource changed on both sides is a conflict. The later modification wins (the `DAV:getlastmodified` of the resource against the time of the local change), a tie goes to the server, and OnConflict can override it.
- A 404 on an update creates the resource again (an edit beats a delete), and a 404 on a delete counts as done.
- A mapped href that is missing from a full listing was deleted on the server. With a time range this applies only when its item is a single event inside the range.

### Authentication

When BearerToken is set it is sent as `Authorization: Bearer`. Otherwise UserName and Password are sent as Basic authentication. Most hosted servers (iCloud, Fastmail) need an app-specific password rather than the account password. HTTPS goes through the TLSOptions of the HTTP client, OpenSSL by default.

### The state

The state is JSON (UTF-8 without BOM, a BOM is accepted on load): the format name `sgcPlannerCalDAVSync` and its version, the calendar URL, the sync token and, for every synced UID, the href, the ETag, the fingerprint and the time the item became changed. StateFileName loads it before the first sync and saves it after each one, through a temporary file that then replaces the file. Keep the state together with the items it describes: a synced item that is missing from Data counts as deleted locally, and the next sync deletes its resource on the server.

### Threading

- SyncAsync and the automatic sync talk to the server in a worker thread and change Data in the main thread, inside one BeginUpdate and EndUpdate. Every event fires in the main thread.
- HTTPClient is used only by the running sync while Busy.
- Destroying the component stops the automatic sync and waits for a running one. Do not free the component inside its own event handlers.

### Example

Sync a Nextcloud calendar every five minutes and keep the state next to the executable.

```pascal
uses
  SysUtils, Classes,
  sgcPlanner_Data, sgcPlannerWS_Classes, sgcPlannerWS_CalDAV;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FSync := TsgcPlannerCalDAVSync.Create(Self);
  FSync.Data := PlannerData;
  FSync.CalendarURL :=
    'https://cloud.example.com/remote.php/dav/calendars/john/personal/';
  FSync.UserName := 'john';
  FSync.Password := FAppPassword; // never stored in the form file
  FSync.StateFileName := ExtractFilePath(ParamStr(0)) + 'caldav.state.json';
  FSync.OnSyncDone := SyncDone;
  FSync.OnError := SyncError;
  // sync at once and then every 5 minutes
  FSync.AutoSyncInterval := 300;
end;

procedure TFormMain.SyncDone(Sender: TObject; aPulled, aPushed, aDeleted,
  aConflicts: Integer);
begin
  memoLog.Lines.Add(Format('pulled %d, pushed %d, deleted %d, conflicts %d',
    [aPulled, aPushed, aDeleted, aConflicts]));
end;

procedure TFormMain.SyncError(Sender: TObject; const aError: string);
begin
  // the sync token is kept, the next sync retries
  memoLog.Lines.Add('sync failed: ' + aError);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` | Public, read only. True while a sync runs. |
| `HTTPClient: TsgcHTTP1Client (read-only)` | `TsgcHTTP1Client` | `__property TsgcHTTP1Client * HTTPClient /* read-only */;` | Public, read only. The sgcWebSockets HTTP client the sync uses. Do not use it while Busy. |
| `LastSyncTime: TDateTime (read-only)` | `TDateTime` | `__property System::TDateTime LastSyncTime /* read-only */;` | Public, read only. The local time at the end of the last sync that succeeded. |
| `State: TsgcPlannerCalDAVSyncState (read-only)` | [TsgcPlannerCalDAVSyncState](../types/TsgcPlannerCalDAVSyncState.md) | `__property TsgcPlannerCalDAVSyncState * State /* read-only */;` | Public, read only. The sync state: calendar URL, sync token and one entry per synced UID (LocalId, Href, ETag, Fingerprint, DirtyTime). Change it only while not Busy. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Default True. Sync and SyncAsync do nothing and return False while Active is False. The automatic sync of AutoSyncInterval runs only while Active. |
| `AutoSyncInterval: Integer` | `Integer` | `__property int AutoSyncInterval;` | Seconds between two automatic syncs, 0 (default) turns them off. While Active, a value above 0 syncs at once in a worker thread and then every AutoSyncInterval seconds. |
| `BearerToken: string` | `string` | `__property UnicodeString BearerToken;` | Sent as `Authorization: Bearer` when not empty, instead of Basic authentication. |
| `CalendarURL: string` | `string` | `__property UnicodeString CalendarURL;` | The URL of the calendar collection, not the URL of the server. See CalDAV sync for examples. |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` | The planner data to sync. |
| `Direction: TsgcPlannerCalDAVDirection` | [TsgcPlannerCalDAVDirection](../types/TsgcPlannerCalDAVDirection.md) | `__property TsgcPlannerCalDAVDirection Direction;` | cdsTwoWay (default) reads and writes. cdsPullOnly never writes to the server, so the server always wins. cdsPushOnly only pushes the local changes. |
| `ExcludeIdPrefix: string` | `string` | `__property UnicodeString ExcludeIdPrefix;` | Items whose Id starts with it are never pushed. Default `ics:`, the default IdPrefix of TsgcPlannerICalSubscription. |
| `Password: string` | `string` | `__property UnicodeString Password;` | The password of Basic authentication. |
| `RangeEnd: TDateTime` | `TDateTime` | `__property System::TDateTime RangeEnd;` | Local times that limit a full listing (the time range of calendar-query). 0 (default) leaves that side open. |
| `RangeStart: TDateTime` | `TDateTime` | `__property System::TDateTime RangeStart;` | Local times that limit a full listing (the time range of calendar-query). 0 (default) leaves that side open. |
| `StateFileName: string` | `string` | `__property UnicodeString StateFileName;` | The JSON file of the sync state. It is loaded before the first sync and saved after each one. Empty (default) keeps the state in memory only. |
| `TLSOptions: TsgcHTTPTLS_Options` | `TsgcHTTPTLS_Options` | `__property TsgcHTTPTLS_Options * TLSOptions;` | The TLS options of the HTTP client. |
| `UserName: string` | `string` | `__property UnicodeString UserName;` | The user name of Basic authentication. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConflict: TsgcPlannerCalDAVConflictEvent` | [TsgcPlannerCalDAVConflictEvent](../types/TsgcPlannerCalDAVConflictEvent.md) | `__property TsgcPlannerCalDAVConflictEvent OnConflict;` | A resource changed here and on the server since the last sync: aItem is the local item and aICalendar the body of the server resource. aResolution starts as ccrLastModified (the later change wins, a tie goes to the server). Set ccrKeepLocal, ccrKeepRemote, or ccrSkip to leave both sides as they are in this run. |
| `OnError: TsgcPlannerWSErrorEvent` | [TsgcPlannerWSErrorEvent](../types/TsgcPlannerWSErrorEvent.md) | `__property TsgcPlannerWSErrorEvent OnError;` | aError tells why a sync failed: an HTTP status, a transport error or a sync already running. |
| `OnFilterItem: TsgcPlannerCalDAVFilterItemEvent` | [TsgcPlannerCalDAVFilterItemEvent](../types/TsgcPlannerCalDAVFilterItemEvent.md) | `__property TsgcPlannerCalDAVFilterItemEvent OnFilterItem;` | Called for each local item before it is pushed. Set aSync to False to keep the item off the server. |
| `OnSyncDone: TsgcPlannerCalDAVSyncDoneEvent` | [TsgcPlannerCalDAVSyncDoneEvent](../types/TsgcPlannerCalDAVSyncDoneEvent.md) | `__property TsgcPlannerCalDAVSyncDoneEvent OnSyncDone;` | A sync ended without error: aPulled resources applied here, aPushed written to the server, aDeleted deleted on the server and aConflicts conflicts found. |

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

| Methods | Description |
| --- | --- |
| `Sync` | Runs a sync in the calling (main) thread and returns when it ends. False when not Active, when Busy or when the run failed (OnError tells why). |
| `SyncAsync` | Starts a sync in a worker thread and returns at once. Data is changed and every event fires in the main thread. False when not Active or Busy. |
| `ResetState` | Forgets the sync token and the mapped resources, so the next sync is a full one. Ignored while Busy. |
| `SaveStateToStream` | Writes the state as JSON (UTF-8). |
| `LoadStateFromStream` | Reads a state written by SaveStateToStream or saved in StateFileName. False, with the state unchanged, when the text is not a state of a supported version. |

## Method details

### Sync

Runs a sync in the calling (main) thread and returns when it ends. False when not Active, when Busy or when the run failed (OnError tells why).

```pascal
function Sync: Boolean;
```

```cpp
bool __fastcall Sync();
```

**Returns:** Boolean

### SyncAsync

Starts a sync in a worker thread and returns at once. Data is changed and every event fires in the main thread. False when not Active or Busy.

```pascal
function SyncAsync: Boolean;
```

```cpp
bool __fastcall SyncAsync();
```

**Returns:** Boolean

### ResetState

Forgets the sync token and the mapped resources, so the next sync is a full one. Ignored while Busy.

```pascal
procedure ResetState;
```

```cpp
void __fastcall ResetState();
```

### SaveStateToStream

Writes the state as JSON (UTF-8).

```pascal
procedure SaveStateToStream(aStream: TStream);
```

```cpp
void __fastcall SaveStateToStream(TStream * aStream);
```

### LoadStateFromStream

Reads a state written by SaveStateToStream or saved in StateFileName. False, with the state unchanged, when the text is not a state of a supported version.

```pascal
function LoadStateFromStream(aStream: TStream): Boolean;
```

```cpp
bool __fastcall LoadStateFromStream(TStream * aStream);
```

**Returns:** Boolean

