# TsgcPlannerGoogleSync

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcPlannerGoogleSync (unit sgcPlannerWS_Google)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Default True. Sync and SyncAsync do nothing and return False while Active is False. The automatic sync of AutoSyncInterval runs only while Active. |
| `int AutoSyncInterval { get; set; }` | `int` | Seconds between two automatic syncs, 0 (default) turns them off. While Active, a value above 0 syncs at once in a worker thread and then every AutoSyncInterval seconds. |
| `bool Busy { get; }` | `bool` | Public, read only. True while a sync runs. |
| `string CalendarId { get; set; }` | `string` | The calendar to sync. Default `primary`, the main calendar of the account. The id of another calendar (shown in its settings in Google Calendar) works as well. |
| `TsgcHTTP_Google_Cloud_Calendar_API_Client Client { get; set; }` | `TsgcHTTP_Google_Cloud_Calendar_API_Client` | The sgcWebSockets Google Calendar client that authenticates and sends the requests. The application must not use it while Busy. |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` | The planner data to sync. |
| `TsgcPlannerGoogleDirection Direction { get; set; }` | [TsgcPlannerGoogleDirection](../types/TsgcPlannerGoogleDirection.md) | gsdTwoWay (default) reads and writes. gsdPullOnly never writes to Google and local changes never count, so Google always wins. gsdPushOnly only pushes the local changes and does not read the changes made in Google. |
| `string ExcludeIdPrefix { get; set; }` | `string` | Items whose Id starts with it are never pushed. Default `ics:`, the default IdPrefix of TsgcPlannerICalSubscription, so the events of a subscription do not go to Google. |
| `DateTime LastSyncTime { get; }` | `DateTime` | Public, read only. The local time at the end of the last sync that succeeded. |
| `TsgcPlannerGoogleConflictEvent OnConflict { get; set; }` | [TsgcPlannerGoogleConflictEvent](../types/TsgcPlannerGoogleConflictEvent.md) | An item changed here and in Google since the last sync: aItem is the local item and aEventJSON the event as Google returned it. aResolution starts as gcrLastModified (the later change wins, a tie goes to Google). Set gcrKeepLocal, gcrKeepRemote, or gcrSkip to leave both sides as they are in this run (the item stays changed). An edit against a delete is not reported here, the edit wins. |
| `TsgcPlannerWSErrorEvent OnError { get; set; }` | [TsgcPlannerWSErrorEvent](../types/TsgcPlannerWSErrorEvent.md) | aError tells why a sync failed: an HTTP status, an authorization error or a sync already running. It also reports, once per rule, a recurrence rule the planner cannot expand; that rule is still synced unchanged. |
| `TsgcPlannerGoogleFilterItemEvent OnFilterItem { get; set; }` | [TsgcPlannerGoogleFilterItemEvent](../types/TsgcPlannerGoogleFilterItemEvent.md) | Called for each local item before it is pushed. Set aSync to False to keep the item out of Google. |
| `TsgcPlannerGoogleSyncDoneEvent OnSyncDone { get; set; }` | [TsgcPlannerGoogleSyncDoneEvent](../types/TsgcPlannerGoogleSyncDoneEvent.md) | A sync ended without error: aPulled events applied here, aPushed items written to Google, aDeleted events deleted in Google and aConflicts conflicts found. |
| `TsgcPlannerGoogleSyncState State { get; }` | [TsgcPlannerGoogleSyncState](../types/TsgcPlannerGoogleSyncState.md) | Public, read only. The sync state: sync token, calendar id, time zone and one entry per mapped item. Change it only while not Busy. |
| `string StateFileName { get; set; }` | `string` | The JSON file of the sync state. It is loaded before the first sync and saved after each one. Empty (default) keeps the state in memory only. |
| `string TimeZone { get; set; }` | `string` | The IANA time zone name (for example `Europe/Madrid`) written with recurring events and their instances, which Google requires. Empty (default) uses the time zone of the calendar, read once. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `bool LoadStateFromStream(Stream aStream)` | `bool` | Reads a state written by SaveStateToStream or saved in StateFileName. False, with the state unchanged, when the text is not a state of this format and version. |
| `void ResetState()` | `void` | Forgets the sync token and the mapped items, so the next sync is a full one. Ignored while Busy. |
| `void SaveStateToStream(Stream aStream)` | `void` | Writes the state as JSON (UTF-8), for applications that keep it with their own data instead of StateFileName. |
| `bool Sync()` | `bool` | Runs a sync in the calling (main) thread and returns when it ends. False when not Active, when Busy (OnError tells so) or when the run failed (OnError tells why). |
| `Task<bool> SyncAsync()` | `Task<bool>` | Starts a sync in a worker thread and returns at once. Data is changed and every event fires in the main thread, through Synchronize. False when not Active or Busy. |

