# TsgcPlannerICalSubscription

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcPlannerICalSubscription (unit sgcPlannerWS_ICal)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlannerWS_ICal

**TsgcPlannerICalSubscription** subscribes a TsgcPlannerData to a read-only iCalendar feed (.ics) published on a URL, such as the public or secret address of a Google, Outlook or Apple calendar, a team calendar or a holiday list. It downloads the feed with the HTTP client of sgcWebSockets, reads it with TsgcPlannerICalendar and merges its events into the data. It is part of the sgcPlannerWS bridge package (Registered edition, SGC_PLANNER_ADVANCED).

### Download

- A `webcal://` or `webcals://` URL is fetched as `https://`.
- The component follows up to five redirects (301, 302, 303, 307 and 308) itself, with relative Location values resolved against the current URL.
- It sends If-None-Match and If-Modified-Since with the ETag and Last-Modified of the last imported response. 304 Not Modified skips the import. A change of URL or IdPrefix forgets these validators.
- A body larger than MaxSize, any other status, a transport error or a feed without BEGIN:VCALENDAR fires OnError and leaves the items and the validators as they were, so the next refresh retries.

### Merge

- Every item of the feed gets IdPrefix plus its id: the UID of the event, or UID#RECURRENCE-ID for a modified occurrence. ParentId and RecurrenceParentId get the same prefix.
- New ids are added, existing ids whose fields differ are replaced as a whole, and items of the subscription that are no longer in the feed are deleted, all in one BeginUpdate and EndUpdate of Data.
- An item belongs to the subscription when its Id starts with IdPrefix. With an empty IdPrefix, the items of the last refresh belong to it (kept in memory only). Other items of Data are never touched, so local items and several subscriptions, each with its own IdPrefix, share one data object.
- The RESOURCES names of the feed find the resources of Data, and new resources are added to Data.
- Local edits of subscription items are overwritten by the next refresh that imports. Veto them in OnItemChanging of Data with IsSubscriptionItem, as the example shows.

### Threading

Refresh blocks the calling thread. RefreshAsync and the Active loop download in a worker thread and import in the main thread through Synchronize, so every event fires in the main thread. Destroying the component stops the worker. Do not free the component inside its own event handlers.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Default False. True starts a worker thread that refreshes at once and then every RefreshInterval minutes (only once when RefreshInterval is 0). |
| `bool Busy { get; }` | `bool` | Public, read only. True while a refresh runs. |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` | The planner data the feed is merged into. |
| `TsgcHTTP1Client HTTPClient { get; }` | `TsgcHTTP1Client` | Public, read only. The owned sgcWebSockets HTTP client, for proxy or other settings. Only the running refresh uses it while Busy. |
| `string IdPrefix { get; set; }` | `string` | The prefix of the ids of the feed items. Default `ics:`, which is also the default ExcludeIdPrefix of TsgcPlannerGoogleSync, so feed events are never pushed to Google. |
| `DateTime LastRefreshTime { get; }` | `DateTime` | Public, read only. The local time of the last refresh that succeeded, 0 when none. |
| `int MaxSize { get; set; }` | `int` | The largest body accepted, in bytes. Default 10485760 (10 MB); 0 or less means no limit. |
| `EventHandler OnBeforeRefresh { get; set; }` | `EventHandler` | A refresh starts, before the download. |
| `TsgcPlannerWSErrorEvent OnError { get; set; }` | [TsgcPlannerWSErrorEvent](../types/TsgcPlannerWSErrorEvent.md) | A refresh failed: aError gives the HTTP status, the size limit, too many redirects, a transport error or a feed that does not parse. The items stay as they were. |
| `TsgcPlannerICalWarningEvent OnImportWarning { get; set; }` | [TsgcPlannerICalWarningEvent](../types/TsgcPlannerICalWarningEvent.md) | A part of the feed that TsgcPlannerICalendar skipped or read approximately, with aLine and aMessage. |
| `TsgcPlannerICalRefreshedEvent OnRefreshed { get; set; }` | [TsgcPlannerICalRefreshedEvent](../types/TsgcPlannerICalRefreshedEvent.md) | A refresh succeeded: aAdded, aUpdated and aDeleted items. A 304 Not Modified answer gives 0, 0 and 0. |
| `int RefreshInterval { get; set; }` | `int` | Minutes between two refreshes while Active, 0 (default) means a single refresh. |
| `TsgcHTTPTLS_Options TLSOptions { get; set; }` | `TsgcHTTPTLS_Options` | The TLS options of the owned HTTP client, for HTTPS feeds. |
| `string URL { get; set; }` | `string` | The address of the feed: https://, http://, webcal:// or webcals://. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `bool IsSubscriptionItem(TsgcPlannerItem aItem)` | `bool` | True when aItem belongs to this subscription. |
| `bool Refresh()` | `bool` | Downloads and imports the feed in the calling (main) thread. False when Busy or on an error. |
| `bool RefreshAsync()` | `bool` | Starts a refresh in a worker thread and returns at once. The import and every event run in the main thread. False when Busy. |

