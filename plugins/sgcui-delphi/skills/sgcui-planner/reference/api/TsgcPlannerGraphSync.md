# TsgcPlannerGraphSync

unit: sgcPlannerWS_Graph

Add `sgcPlannerWS_Graph` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlannerWS_Graph

**TsgcPlannerGraphSync** keeps the items of a TsgcPlannerData in two-way sync with one Outlook calendar (Microsoft 365 or Outlook.com) through the Microsoft Graph REST API. It is part of the sgcPlannerWS bridge package (Registered edition) and sends its requests with the HTTP client of sgcWebSockets. The component does not sign in by itself: it sends the OAuth2 bearer token of **AccessToken**, which **OnGetToken** can renew before every sync, for example with the token of a **TsgcHTTPComponentClient_OAuth2_Microsoft**. See Outlook Calendar sync for the app registration in Microsoft Entra ID and a walkthrough of the demo.

- A sync reads the events through `calendarView/delta`: on the first run every event of the window (SyncPastDays before and SyncFutureDays after today), following `@odata.nextLink`, and after that only the changes since the stored `@odata.deltaLink`. A 410 (syncStateNotFound) repeats the read as a full one.
- The events are applied to Data in the main thread, then the local changes are pushed (POST, PATCH and DELETE) and the new event ids, change keys, fingerprints and the delta link are stored in the state.
- Outlook recurring series are mapped both ways: a series master becomes one recurring item with its RRULE, a changed instance becomes a modified occurrence and a cancelled instance becomes a recurrence exception. See Recurring series.
- Local changes are found by fingerprint: an item whose synced fields differ from the last sync is pushed. No modification time per item is needed.
- An item changed on both sides is a conflict. The later change wins, a tie goes to Outlook, and OnConflict can override it. An edit always beats a delete.
- An HTTP or authorization error stops the run, keeps the old delta link (so the next sync retries) and fires OnError.

### Authentication

Every request carries `Authorization: Bearer` with the token of the run. The token needs the delegated permission **Calendars.ReadWrite**. There are two ways to supply it:

- Set **AccessToken** before the sync, for example with a token copied from Graph Explorer while testing.
- Assign **OnGetToken**. It runs in the main thread before every sync, receives the current AccessToken in aToken and can replace it. The value it returns is stored in AccessToken and used for the whole run. A handler typically returns the `AccessToken` of the `TsgcOAuth2_Microsoft_Data` that `TsgcHTTPComponentClient_OAuth2_Microsoft.Authenticate` returns (unit sgcHTTP_OAuth2_Client_Microsoft), with the scopes Calendars.ReadWrite and offline_access.

A sync without a token fails with OnError (*There is no Microsoft Graph access token*). A Graph access token expires after about an hour, so renew it in OnGetToken for long running applications.

### Field mapping

| Planner item | Graph event | Notes |
| --- | --- | --- |
| Title | subject |  |
| Notes | body | Read and written as text (Prefer header `outlook.body-content-type="text"`). |
| AllDay | isAllDay | The end of an all-day event is exclusive on both sides, so there is no shift. |
| Start, Finish | start, end | Read in UTC (Prefer header `outlook.timezone="UTC"`). Written as the wall clock of the item TimeZone with that zone, or in UTC for a floating item. |
| TimeZone | originalStartTimeZone | The zone of a timed item is its current TimeZone when it resolves, else originalStartTimeZone when it resolves (a fixed offset, or a name that the time zone resolver understands), else the item is floating and shown in local time. See Time Zones. |
| ReminderMinutes | isReminderOn, reminderMinutesBeforeStart | -1 means no reminder (isReminderOn false). See Reminders. |

An item read from Outlook gets the id `ms:` plus the event id. An item created in the planner keeps its id: the state maps it to the id of the event that the insert returned. An update is a PATCH with only the fields the planner owns, so Outlook keeps every other field of the event.

### Recurring series

`calendarView/delta` stays the change feed. When it returns a seriesMaster, an occurrence or an exception (an entry with seriesMasterId), or removes the id of a known instance, the run reads that series from the events endpoint: `GET me/events/{id}` for the master and `me/events/{id}/instances` for the instances of the sync window.

- The master is one planner item, `ms:` plus its id, whose RecurrenceRule maps the patternedRecurrence of the event. The planner expands the rule, so the plain occurrences are not items.
- An exception (an instance changed in Outlook) is a modified occurrence: RecurrenceParentId is the master item and RecurrenceTime is its originalStart in the wall clock of the series.
- An occurrence that the rule generates between the first and the last instance returned, and that is missing from the instances, was cancelled. Its date goes to RecurrenceExceptions.
- The zone of the series follows the item zone mapping. When originalStartTimeZone does not resolve, recurrenceTimeZone is used.
- A local series is pushed as a seriesMaster with its recurrence. A PATCH sends the recurrence again only when the rule changed. A new local exception date deletes that instance in Outlook, and a local modified occurrence patches the instance that its RecurrenceTime replaces.
- The state entry of a series also keeps the rule, the exception dates and the instance ids of the last sync, in Extra, so the next run knows what changed.

| Graph pattern | RecurrenceRule |
| --- | --- |
| daily | FREQ=DAILY |
| weekly, daysOfWeek, firstDayOfWeek | FREQ=WEEKLY with BYDAY and WKST |
| absoluteMonthly, dayOfMonth | FREQ=MONTHLY with BYMONTHDAY |
| relativeMonthly, daysOfWeek, index | FREQ=MONTHLY with BYDAY and an ordinal: first to fourth are 1 to 4, last is -1 |
| absoluteYearly, month, dayOfMonth | FREQ=YEARLY with BYMONTH and BYMONTHDAY |
| relativeYearly, month, daysOfWeek, index | FREQ=YEARLY with BYMONTH and BYDAY |
| interval | INTERVAL |
| range numbered, endDate, noEnd | COUNT, UNTIL (a date, inclusive), no end |

A rule that Graph cannot express is written as the closest pattern:

- A BYDAY entry with the ordinal 5, or -2 to -5, becomes last.
- A negative BYMONTHDAY becomes the day counted from 31 (-1 is 31, which Outlook moves to the last day of a shorter month).
- A MONTHLY rule with BYDAY and no ordinal, and a DAILY rule with BYDAY, become weekly on those days.
- Only the first month of a BYMONTH list and the ordinal of the first BYDAY entry are kept.
- A relativeMonthly or relativeYearly pattern with several daysOfWeek (for example the first weekday of the month) is read as that ordinal of each day, because the planner has no BYSETPOS.

In the .NET Community edition, which has no recurrence engine, the sync keeps the earlier behaviour: series masters are skipped, each occurrence is a plain item and recurring items are not pushed. See Calendar sync and iCalendar in .NET.

### Limitations

- Location, categories, attendees, importance and online meeting data of the events are not mapped. Status, Progress, Color, Tags, Resources and the dependencies of the items are not sent to Outlook.
- Only the window of SyncPastDays and SyncFutureDays is synced. An event that leaves the window is reported by the delta query as removed.

### Threading

- SyncAsync and the automatic sync talk to Graph in a worker thread and change Data in the main thread, inside one BeginUpdate and EndUpdate, so the views repaint once. Every event fires in the main thread, OnGetToken included.
- Destroying the component stops the automatic sync and waits for a running one. Do not free the component inside its own event handlers.

### TsgcPlannerGraphEvent

TsgcPlannerGraphEvent, in the same unit, reads and writes one Graph event resource, for example the aEventJSON of OnConflict. Its recurrence members:

| Member | Type | Description |
| --- | --- | --- |
| IsSeriesMaster | Boolean | Function. The event type is seriesMaster. |
| IsInstance | Boolean | Function. An occurrence or an exception of a series: the event has a seriesMasterId. |
| IsException | Boolean | Function. An instance of a series that was changed in Outlook. |
| OriginalStart | TsgcPlannerTime | The UTC start that an instance replaces (originalStart), 0 when there is none. |
| ParentLocalId, RecurrenceTime | string, TsgcPlannerTime | The planner id of the series of an exception and the start it replaces, in the wall clock of the series. The sync sets them, and AssignToItem copies them to RecurrenceParentId and RecurrenceTime. |
| RecurrenceExceptions | string | The cancelled occurrences of a series master, in the format of the item RecurrenceExceptions. The sync sets it. It is never read from or written to JSON. |
| RecurrenceRule | string | The RRULE of the recurrence of a series master, without the RRULE: prefix. ToJSON writes a patternedRecurrence when it is not empty. |
| RecurrenceTimeZone | string | range.recurrenceTimeZone of the recurrence. |

In .NET IsSeriesMaster, IsInstance and IsException are methods too, and OriginalStart and RecurrenceTime are long values in minutes, like the other planner times.

### Example

A sync object for a form: the token comes from a Microsoft sign in, the state is saved next to the executable and the calendar syncs every five minutes.

```pascal
uses
  SysUtils, Classes,
  sgcHTTP_OAuth2_Client_Microsoft, sgcPlanner_Data, sgcPlannerWS_Classes,
  sgcPlannerWS_Graph;

type
  TOutlookSync = class
  private
    FClientId: string;
    FOAuth: TsgcHTTPComponentClient_OAuth2_Microsoft;
    FLog: TStrings;
    FSync: TsgcPlannerGraphSync;
    procedure GetToken(Sender: TObject; var aToken: string);
    procedure SyncDone(Sender: TObject; aPulled, aPushed, aDeleted,
      aConflicts: Integer);
    procedure SyncError(Sender: TObject; const aError: string);
  public
    constructor Create(aData: TsgcPlannerData; aLog: TStrings;
      const aClientId: string);
    destructor Destroy; override;
  end;

constructor TOutlookSync.Create(aData: TsgcPlannerData; aLog: TStrings;
  const aClientId: string);
begin
  inherited Create;
  FLog := aLog;
  FClientId := aClientId;
  // the browser redirect comes back to http://localhost:8080
  FOAuth := TsgcHTTPComponentClient_OAuth2_Microsoft.Create(nil);
  FOAuth.LocalServerOptions.SSL := False;
  FOAuth.LocalServerOptions.Port := 8080;
  FOAuth.LocalServerOptions.RedirectURL := 'http://localhost:8080';

  FSync := TsgcPlannerGraphSync.Create(nil);
  FSync.Data := aData;
  FSync.StateFileName := ExtractFilePath(ParamStr(0)) + 'outlook.state.json';
  FSync.OnGetToken := GetToken;
  FSync.OnSyncDone := SyncDone;
  FSync.OnError := SyncError;
  // sync at once and then every 5 minutes
  FSync.AutoSyncInterval := 300;
end;

destructor TOutlookSync.Destroy;
begin
  // stops the automatic sync and waits for a running one
  FSync.Free;
  FOAuth.Free;
  inherited;
end;

procedure TOutlookSync.GetToken(Sender: TObject; var aToken: string);
var
  oScopes: TStringList;
  vData: TsgcOAuth2_Microsoft_Data;
begin
  if aToken <> '' then
    Exit; // a real application renews the token before it expires
  oScopes := TStringList.Create;
  try
    oScopes.Add('Calendars.ReadWrite');
    oScopes.Add('offline_access');
    // "common" accepts work and personal accounts, a public client
    // has no secret
    vData := FOAuth.Authenticate('common', FClientId, '', oScopes);
    if vData <> nil then
      aToken := vData.AccessToken;
  finally
    oScopes.Free;
  end;
end;

procedure TOutlookSync.SyncDone(Sender: TObject; aPulled, aPushed, aDeleted,
  aConflicts: Integer);
begin
  FLog.Add(Format('pulled %d, pushed %d, deleted %d, conflicts %d',
    [aPulled, aPushed, aDeleted, aConflicts]));
end;

procedure TOutlookSync.SyncError(Sender: TObject; const aError: string);
begin
  // the delta link is kept, the next sync retries
  FLog.Add('sync failed: ' + aError);
end;
```

### Example: a recurring series and an offline test

AddWeeklyReview adds a weekly series with one exception date and one modified occurrence, and the next sync pushes the series as a seriesMaster. TOfflineGraphSync overrides the transport methods, so a test reads recorded Graph pages from files, the series master and its instances included.

```pascal
uses
  SysUtils, Classes,
  sgcPlanner_Data, sgcPlannerWS_Graph;

type
  // reads recorded Graph pages from files, for a test without network
  TOfflineGraphSync = class(TsgcPlannerGraphSync)
  private
    FFolder: string;
    function DoReadFile(const aName: string; out aStatus: Integer): string;
  protected
    function DoListEvents(const aURL: string; out aStatus: Integer)
      : string; override;
    function DoGetEvent(const aEventId: string; out aStatus: Integer)
      : string; override;
    function DoListInstances(const aEventId, aURL: string;
      out aStatus: Integer): string; override;
  public
    property Folder: string read FFolder write FFolder;
  end;

function TOfflineGraphSync.DoReadFile(const aName: string;
  out aStatus: Integer): string;
var
  oFile: TStringList;
begin
  Result := '';
  aStatus := 404;
  if not FileExists(FFolder + aName) then
    Exit;
  oFile := TStringList.Create;
  try
    oFile.LoadFromFile(FFolder + aName);
    Result := oFile.Text;
    aStatus := 200;
  finally
    oFile.Free;
  end;
end;

function TOfflineGraphSync.DoListEvents(const aURL: string;
  out aStatus: Integer): string;
begin
  Result := DoReadFile('delta.json', aStatus);
end;

function TOfflineGraphSync.DoGetEvent(const aEventId: string;
  out aStatus: Integer): string;
begin
  // GET me/events/<id>: the series master
  Result := DoReadFile('master_' + aEventId + '.json', aStatus);
end;

function TOfflineGraphSync.DoListInstances(const aEventId, aURL: string;
  out aStatus: Integer): string;
begin
  // me/events/<id>/instances of the sync window
  Result := DoReadFile('instances_' + aEventId + '.json', aStatus);
end;

procedure AddWeeklyReview(aData: TsgcPlannerData);
var
  oSeries, oMoved: TsgcPlannerItem;
begin
  aData.BeginUpdate;
  try
    // pushed to Outlook as one seriesMaster with a weekly pattern
    oSeries := aData.AddItem('review');
    oSeries.Title := 'Weekly review';
    oSeries.Start := EncodeDate(2026, 11, 2) + EncodeTime(9, 0, 0, 0);
    oSeries.Finish := EncodeDate(2026, 11, 2) + EncodeTime(9, 30, 0, 0);
    oSeries.TimeZone := 'Europe/Madrid';
    oSeries.RecurrenceRule := 'FREQ=WEEKLY;BYDAY=MO;COUNT=10';
    // an exception date deletes that instance in Outlook
    oSeries.RecurrenceExceptions := '2026-11-16';
    // a modified occurrence patches the instance it replaces
    oMoved := aData.AddItem('review-1123');
    oMoved.Title := 'Weekly review (late)';
    oMoved.RecurrenceParentId := 'review';
    oMoved.RecurrenceDate := EncodeDate(2026, 11, 23) + EncodeTime(9, 0, 0, 0);
    oMoved.Start := EncodeDate(2026, 11, 23) + EncodeTime(12, 0, 0, 0);
    oMoved.Finish := EncodeDate(2026, 11, 23) + EncodeTime(12, 30, 0, 0);
  finally
    aData.EndUpdate;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `AccessToken: string` | `string` | `__property UnicodeString AccessToken;` | Public. The OAuth2 bearer token sent with every request. OnGetToken can renew it before each sync. |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` | Public, read only. True while a sync runs. |
| `LastSyncTime: TDateTime (read-only)` | `TDateTime` | `__property System::TDateTime LastSyncTime /* read-only */;` | Public, read only. The local time at the end of the last sync that succeeded. |
| `State: TsgcPlannerGoogleSyncState (read-only)` | [TsgcPlannerGoogleSyncState](../types/TsgcPlannerGoogleSyncState.md) | `__property TsgcPlannerGoogleSyncState * State /* read-only */;` | Public, read only. The sync state, the same class the Google sync uses: SyncToken holds the delta link, and each entry keeps the event id, the change key in ETag, the lastModifiedDateTime in Updated and the fingerprint. Change it only while not Busy. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Default True. Sync and SyncAsync do nothing and return False while Active is False. The automatic sync of AutoSyncInterval runs only while Active. |
| `AutoSyncInterval: Integer` | `Integer` | `__property int AutoSyncInterval;` | Seconds between two automatic syncs, 0 (default) turns them off. While Active, a value above 0 syncs at once in a worker thread and then every AutoSyncInterval seconds. |
| `CalendarId: string` | `string` | `__property UnicodeString CalendarId;` | The Graph id of the calendar to sync. Empty (default) uses the default calendar of the account (`me/calendar`), any other value `me/calendars/` plus the id. |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` | The planner data to sync. |
| `Direction: TsgcPlannerGraphDirection` | [TsgcPlannerGraphDirection](../types/TsgcPlannerGraphDirection.md) | `__property TsgcPlannerGraphDirection Direction;` | mgdTwoWay (default) reads and writes. mgdPullOnly never writes to Outlook and local changes never count, so Outlook always wins. mgdPushOnly only pushes the local changes and does not read the changes made in Outlook. |
| `ExcludeIdPrefix: string` | `string` | `__property UnicodeString ExcludeIdPrefix;` | Items whose Id starts with it are never pushed. Default `ics:`, the default IdPrefix of TsgcPlannerICalSubscription, so the events of a subscription do not go to Outlook. |
| `StateFileName: string` | `string` | `__property UnicodeString StateFileName;` | The JSON file of the sync state. It is loaded before the first sync and saved after each one. Empty (default) keeps the state in memory only. |
| `SyncFutureDays: Integer` | `Integer` | `__property int SyncFutureDays;` | Days after today in the window of a full read. Default 365. |
| `SyncPastDays: Integer` | `Integer` | `__property int SyncPastDays;` | Days before today in the window of a full read. Default 30. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConflict: TsgcPlannerGraphConflictEvent` | [TsgcPlannerGraphConflictEvent](../types/TsgcPlannerGraphConflictEvent.md) | `__property TsgcPlannerGraphConflictEvent OnConflict;` | An item changed here and in Outlook since the last sync: aItem is the local item and aEventJSON the event as Graph returned it. aResolution starts as mgrLastModified (the later change wins, a tie goes to Outlook). Set mgrKeepLocal, mgrKeepRemote, or mgrSkip to leave both sides as they are in this run (the item stays changed). An edit against a delete is not reported here, the edit wins. |
| `OnError: TsgcPlannerWSErrorEvent` | [TsgcPlannerWSErrorEvent](../types/TsgcPlannerWSErrorEvent.md) | `__property TsgcPlannerWSErrorEvent OnError;` | aError tells why a sync failed: an HTTP status, a missing or expired token or a sync already running. |
| `OnFilterItem: TsgcPlannerGraphFilterItemEvent` | [TsgcPlannerGraphFilterItemEvent](../types/TsgcPlannerGraphFilterItemEvent.md) | `__property TsgcPlannerGraphFilterItemEvent OnFilterItem;` | Called for each local item before it is pushed. Set aSync to False to keep the item out of Outlook. |
| `OnGetToken: TsgcPlannerGraphGetTokenEvent` | [TsgcPlannerGraphGetTokenEvent](../types/TsgcPlannerGraphGetTokenEvent.md) | `__property TsgcPlannerGraphGetTokenEvent OnGetToken;` | Called in the main thread before each sync. aToken holds AccessToken; set it to a valid bearer token with the Calendars.ReadWrite permission. |
| `OnSyncDone: TsgcPlannerGraphSyncDoneEvent` | [TsgcPlannerGraphSyncDoneEvent](../types/TsgcPlannerGraphSyncDoneEvent.md) | `__property TsgcPlannerGraphSyncDoneEvent OnSyncDone;` | A sync ended without error: aPulled events applied here, aPushed items written to Outlook, aDeleted events deleted in Outlook and aConflicts conflicts found. |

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
| `ResetState` | Forgets the delta link and the mapped items, so the next sync is a full one. Ignored while Busy. |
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

Forgets the delta link and the mapped items, so the next sync is a full one. Ignored while Busy.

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

