# TsgcPlannerGoogleSync

unit: sgcPlannerWS_Google

Add `sgcPlannerWS_Google` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlannerWS_Google

**TsgcPlannerGoogleSync** keeps the items of a TsgcPlannerData in two-way sync with one Google Calendar. It is part of the sgcPlannerWS bridge package (Registered edition) and calls the Google Calendar API through the **TsgcHTTPGoogleCloud_Calendar_Client** of sgcWebSockets. The client is used only as the authenticated transport: the component calls its API level methods (Event_List, Event_Insert, Event_Patch, Event_Delete and Calendar_Get) and reads and writes the event JSON itself, so the calendar id `primary` works and the OnError of the client is left to the application. See Google Calendar sync for the Google Cloud setup, the field mapping, the conflict rule and the state file.

- A sync lists the changed events (with the stored sync token, else all of them, following nextPageToken), applies them to Data in the main thread, then pushes the local changes (inserts, updates and deletes) and stores the new event ids, etags, fingerprints and sync token in the state.
- Local changes are found by fingerprint: an item whose synced fields differ from the last sync is pushed. No modification time per item is needed.
- An item changed on both sides is a conflict. The later change wins, a tie goes to Google, and OnConflict can override it. An edit always beats a delete.
- An HTTP or authorization error stops the run, keeps the old sync token (so the next sync retries) and fires OnError.

### Time zones and reminders

- The TimeZone of a timed item is written as start.timeZone and end.timeZone, plus the private extended property sgcPlannerTimeZone. When an event is read back, that property restores the TimeZone and the times are converted to the wall clock of the zone. An event without it is read in local time with an empty TimeZone. See Time Zones.
- ReminderMinutes is the first popup override of reminders.overrides, -1 when there is none. It is sent on an insert, and on an update only when it changed since the last sync: the state entry keeps the value Google holds in ReminderMinutes, and the PATCH then carries reminders (TsgcPlannerGoogleEvent.PatchReminders). A removed reminder sends useDefault true with no overrides. A PATCH for other fields leaves the reminders of the event as they are, and a reminder changed in Google is pulled. See Reminders on update and Reminders.

### Threading

- SyncAsync and the automatic sync talk to Google in a worker thread and change Data in the main thread, inside one BeginUpdate and EndUpdate, so the views repaint once. Every event fires in the main thread.
- While Busy, only the running sync uses Client. Do not call the client from the application at that time.
- Destroying the component stops the automatic sync and waits for a running one. Do not free the component inside its own event handlers.

### Example

A sync object for a form or a service: OAuth2 with a Desktop app client, the state saved next to the executable, an automatic sync every five minutes and a log.

```pascal
uses
  SysUtils, Classes,
  sgcHTTP, sgcHTTP_Google_Cloud, sgcPlanner_Data, sgcPlannerWS_Classes,
  sgcPlannerWS_Google;

type
  TCalendarSync = class
  private
    FClient: TsgcHTTPGoogleCloud_Calendar_Client;
    FLog: TStrings;
    FSync: TsgcPlannerGoogleSync;
    procedure SyncDone(Sender: TObject; aPulled, aPushed, aDeleted,
      aConflicts: Integer);
    procedure SyncError(Sender: TObject; const aError: string);
  public
    constructor Create(aData: TsgcPlannerData; aLog: TStrings;
      const aClientId, aClientSecret: string);
    destructor Destroy; override;
    procedure SyncNow;
  end;

constructor TCalendarSync.Create(aData: TsgcPlannerData; aLog: TStrings;
  const aClientId, aClientSecret: string);
begin
  inherited Create;
  FLog := aLog;
  // the sgcWebSockets client: OAuth2 with a Desktop app client of Google
  FClient := TsgcHTTPGoogleCloud_Calendar_Client.Create(nil);
  FClient.GoogleCloudOptions.Authentication := gcaOAuth2;
  FClient.GoogleCloudOptions.OAuth2.ClientId := aClientId;
  FClient.GoogleCloudOptions.OAuth2.ClientSecret := aClientSecret;
  FClient.GoogleCloudOptions.OAuth2.LocalIP := '127.0.0.1';
  FClient.GoogleCloudOptions.OAuth2.LocalPort := 8080;
  FClient.Scopes.CalendarsReadWrite := True;
  FClient.Scopes.EventsReadWrite := True;

  FSync := TsgcPlannerGoogleSync.Create(nil);
  FSync.Client := FClient;
  FSync.Data := aData;
  FSync.CalendarId := 'primary';
  // keep the sync token and the mapping next to the saved items
  FSync.StateFileName := ExtractFilePath(ParamStr(0)) + 'calendar.state.json';
  FSync.OnSyncDone := SyncDone;
  FSync.OnError := SyncError;
  // sync at once and then every 5 minutes
  FSync.AutoSyncInterval := 300;
end;

destructor TCalendarSync.Destroy;
begin
  // stops the automatic sync and waits for a running one
  FSync.Free;
  FClient.Free;
  inherited;
end;

procedure TCalendarSync.SyncNow;
begin
  if not FSync.SyncAsync then
    FLog.Add('a sync is already running');
end;

procedure TCalendarSync.SyncDone(Sender: TObject; aPulled, aPushed, aDeleted,
  aConflicts: Integer);
begin
  FLog.Add(Format('pulled %d, pushed %d, deleted %d, conflicts %d',
    [aPulled, aPushed, aDeleted, aConflicts]));
end;

procedure TCalendarSync.SyncError(Sender: TObject; const aError: string);
begin
  // the sync token is kept, the next sync retries
  FLog.Add('sync failed: ' + aError);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` | Public, read only. True while a sync runs. |
| `LastSyncTime: TDateTime (read-only)` | `TDateTime` | `__property System::TDateTime LastSyncTime /* read-only */;` | Public, read only. The local time at the end of the last sync that succeeded. |
| `State: TsgcPlannerGoogleSyncState (read-only)` | [TsgcPlannerGoogleSyncState](../types/TsgcPlannerGoogleSyncState.md) | `__property TsgcPlannerGoogleSyncState * State /* read-only */;` | Public, read only. The sync state: sync token, calendar id, time zone and one entry per mapped item. Change it only while not Busy. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Default True. Sync and SyncAsync do nothing and return False while Active is False. The automatic sync of AutoSyncInterval runs only while Active. |
| `AutoSyncInterval: Integer` | `Integer` | `__property int AutoSyncInterval;` | Seconds between two automatic syncs, 0 (default) turns them off. While Active, a value above 0 syncs at once in a worker thread and then every AutoSyncInterval seconds. |
| `CalendarId: string` | `string` | `__property UnicodeString CalendarId;` | The calendar to sync. Default `primary`, the main calendar of the account. The id of another calendar (shown in its settings in Google Calendar) works as well. |
| `Client: TsgcHTTPGoogleCloud_Calendar_Client` | `TsgcHTTPGoogleCloud_Calendar_Client` | `__property TsgcHTTPGoogleCloud_Calendar_Client * Client;` | The sgcWebSockets Google Calendar client that authenticates and sends the requests. The application must not use it while Busy. |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` | The planner data to sync. |
| `Direction: TsgcPlannerGoogleDirection` | [TsgcPlannerGoogleDirection](../types/TsgcPlannerGoogleDirection.md) | `__property TsgcPlannerGoogleDirection Direction;` | gsdTwoWay (default) reads and writes. gsdPullOnly never writes to Google and local changes never count, so Google always wins. gsdPushOnly only pushes the local changes and does not read the changes made in Google. |
| `ExcludeIdPrefix: string` | `string` | `__property UnicodeString ExcludeIdPrefix;` | Items whose Id starts with it are never pushed. Default `ics:`, the default IdPrefix of TsgcPlannerICalSubscription, so the events of a subscription do not go to Google. |
| `StateFileName: string` | `string` | `__property UnicodeString StateFileName;` | The JSON file of the sync state. It is loaded before the first sync and saved after each one. Empty (default) keeps the state in memory only. |
| `TimeZone: string` | `string` | `__property UnicodeString TimeZone;` | The IANA time zone name (for example `Europe/Madrid`) written with recurring events and their instances, which Google requires. Empty (default) uses the time zone of the calendar, read once. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConflict: TsgcPlannerGoogleConflictEvent` | [TsgcPlannerGoogleConflictEvent](../types/TsgcPlannerGoogleConflictEvent.md) | `__property TsgcPlannerGoogleConflictEvent OnConflict;` | An item changed here and in Google since the last sync: aItem is the local item and aEventJSON the event as Google returned it. aResolution starts as gcrLastModified (the later change wins, a tie goes to Google). Set gcrKeepLocal, gcrKeepRemote, or gcrSkip to leave both sides as they are in this run (the item stays changed). An edit against a delete is not reported here, the edit wins. |
| `OnError: TsgcPlannerWSErrorEvent` | [TsgcPlannerWSErrorEvent](../types/TsgcPlannerWSErrorEvent.md) | `__property TsgcPlannerWSErrorEvent OnError;` | aError tells why a sync failed: an HTTP status, an authorization error or a sync already running. It also reports, once per rule, a recurrence rule the planner cannot expand; that rule is still synced unchanged. |
| `OnFilterItem: TsgcPlannerGoogleFilterItemEvent` | [TsgcPlannerGoogleFilterItemEvent](../types/TsgcPlannerGoogleFilterItemEvent.md) | `__property TsgcPlannerGoogleFilterItemEvent OnFilterItem;` | Called for each local item before it is pushed. Set aSync to False to keep the item out of Google. |
| `OnSyncDone: TsgcPlannerGoogleSyncDoneEvent` | [TsgcPlannerGoogleSyncDoneEvent](../types/TsgcPlannerGoogleSyncDoneEvent.md) | `__property TsgcPlannerGoogleSyncDoneEvent OnSyncDone;` | A sync ended without error: aPulled events applied here, aPushed items written to Google, aDeleted events deleted in Google and aConflicts conflicts found. |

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
| `Sync` | Runs a sync in the calling (main) thread and returns when it ends. False when not Active, when Busy (OnError tells so) or when the run failed (OnError tells why). |
| `SyncAsync` | Starts a sync in a worker thread and returns at once. Data is changed and every event fires in the main thread, through Synchronize. False when not Active or Busy. |
| `ResetState` | Forgets the sync token and the mapped items, so the next sync is a full one. Ignored while Busy. |
| `SaveStateToStream` | Writes the state as JSON (UTF-8), for applications that keep it with their own data instead of StateFileName. |
| `LoadStateFromStream` | Reads a state written by SaveStateToStream or saved in StateFileName. False, with the state unchanged, when the text is not a state of this format and version. |

## Method details

### Sync

Runs a sync in the calling (main) thread and returns when it ends. False when not Active, when Busy (OnError tells so) or when the run failed (OnError tells why).

```pascal
function Sync: Boolean;
```

```cpp
bool __fastcall Sync();
```

**Returns:** Boolean

### SyncAsync

Starts a sync in a worker thread and returns at once. Data is changed and every event fires in the main thread, through Synchronize. False when not Active or Busy.

```pascal
function SyncAsync: Boolean;
```

```cpp
bool __fastcall SyncAsync();
```

**Returns:** Boolean

### ResetState

Forgets the sync token and the mapped items, so the next sync is a full one. Ignored while Busy.

```pascal
procedure ResetState;
```

```cpp
void __fastcall ResetState();
```

### SaveStateToStream

Writes the state as JSON (UTF-8), for applications that keep it with their own data instead of StateFileName.

```pascal
procedure SaveStateToStream(aStream: TStream);
```

```cpp
void __fastcall SaveStateToStream(TStream * aStream);
```

### LoadStateFromStream

Reads a state written by SaveStateToStream or saved in StateFileName. False, with the state unchanged, when the text is not a state of this format and version.

```pascal
function LoadStateFromStream(aStream: TStream): Boolean;
```

```cpp
bool __fastcall LoadStateFromStream(TStream * aStream);
```

**Returns:** Boolean

