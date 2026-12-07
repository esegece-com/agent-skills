# TsgcPlannerICalSubscription

unit: sgcPlannerWS_ICal

Add `sgcPlannerWS_ICal` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

### Example

A team calendar shown next to the local items, refreshed every hour, with the feed events read-only in the views.

```pascal
uses
  SysUtils, Classes,
  sgcPlanner_Data, sgcPlannerWS_Classes, sgcPlannerWS_ICal;

type
  TTeamFeed = class
  private
    FLog: TStrings;
    FSubscription: TsgcPlannerICalSubscription;
    procedure ItemChanging(Sender: TObject; aItem: TsgcPlannerItem;
      const aFields: TsgcPlannerItemFields; var aAccept: Boolean);
    procedure Refreshed(Sender: TObject; aAdded, aUpdated, aDeleted: Integer);
    procedure FeedError(Sender: TObject; const aError: string);
  public
    constructor Create(aData: TsgcPlannerData; aLog: TStrings;
      const aURL: string);
    destructor Destroy; override;
  end;

constructor TTeamFeed.Create(aData: TsgcPlannerData; aLog: TStrings;
  const aURL: string);
begin
  inherited Create;
  FLog := aLog;
  FSubscription := TsgcPlannerICalSubscription.Create(nil);
  FSubscription.Data := aData;
  FSubscription.URL := aURL; // webcal:// is fetched as https://
  FSubscription.IdPrefix := 'team:';
  FSubscription.RefreshInterval := 60; // minutes
  FSubscription.OnRefreshed := Refreshed;
  FSubscription.OnError := FeedError;
  // feed events are read only in the views
  aData.OnItemChanging := ItemChanging;
  // refresh at once, then every hour
  FSubscription.Active := True;
end;

destructor TTeamFeed.Destroy;
begin
  FSubscription.Free;
  inherited;
end;

procedure TTeamFeed.ItemChanging(Sender: TObject; aItem: TsgcPlannerItem;
  const aFields: TsgcPlannerItemFields; var aAccept: Boolean);
begin
  if FSubscription.IsSubscriptionItem(aItem) then
    aAccept := False;
end;

procedure TTeamFeed.Refreshed(Sender: TObject;
  aAdded, aUpdated, aDeleted: Integer);
begin
  FLog.Add(Format('added %d, updated %d, deleted %d',
    [aAdded, aUpdated, aDeleted]));
end;

procedure TTeamFeed.FeedError(Sender: TObject; const aError: string);
begin
  // the items of the last good refresh stay in place
  FLog.Add('feed failed: ' + aError);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` | Public, read only. True while a refresh runs. |
| `HTTPClient: TsgcHTTP1Client (read-only)` | `TsgcHTTP1Client` | `__property TsgcHTTP1Client * HTTPClient /* read-only */;` | Public, read only. The owned sgcWebSockets HTTP client, for proxy or other settings. Only the running refresh uses it while Busy. |
| `LastRefreshTime: TDateTime (read-only)` | `TDateTime` | `__property System::TDateTime LastRefreshTime /* read-only */;` | Public, read only. The local time of the last refresh that succeeded, 0 when none. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Default False. True starts a worker thread that refreshes at once and then every RefreshInterval minutes (only once when RefreshInterval is 0). |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` | The planner data the feed is merged into. |
| `IdPrefix: string` | `string` | `__property UnicodeString IdPrefix;` | The prefix of the ids of the feed items. Default `ics:`, which is also the default ExcludeIdPrefix of TsgcPlannerGoogleSync, so feed events are never pushed to Google. |
| `MaxSize: Integer` | `Integer` | `__property int MaxSize;` | The largest body accepted, in bytes. Default 10485760 (10 MB); 0 or less means no limit. |
| `RefreshInterval: Integer` | `Integer` | `__property int RefreshInterval;` | Minutes between two refreshes while Active, 0 (default) means a single refresh. |
| `TLSOptions: TsgcHTTPTLS_Options` | `TsgcHTTPTLS_Options` | `__property TsgcHTTPTLS_Options * TLSOptions;` | The TLS options of the owned HTTP client, for HTTPS feeds. |
| `URL: string` | `string` | `__property UnicodeString URL;` | The address of the feed: https://, http://, webcal:// or webcals://. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` | A refresh starts, before the download. |
| `OnError: TsgcPlannerWSErrorEvent` | [TsgcPlannerWSErrorEvent](../types/TsgcPlannerWSErrorEvent.md) | `__property TsgcPlannerWSErrorEvent OnError;` | A refresh failed: aError gives the HTTP status, the size limit, too many redirects, a transport error or a feed that does not parse. The items stay as they were. |
| `OnImportWarning: TsgcPlannerICalWarningEvent` | [TsgcPlannerICalWarningEvent](../types/TsgcPlannerICalWarningEvent.md) | `__property TsgcPlannerICalWarningEvent OnImportWarning;` | A part of the feed that TsgcPlannerICalendar skipped or read approximately, with aLine and aMessage. |
| `OnRefreshed: TsgcPlannerICalRefreshedEvent` | [TsgcPlannerICalRefreshedEvent](../types/TsgcPlannerICalRefreshedEvent.md) | `__property TsgcPlannerICalRefreshedEvent OnRefreshed;` | A refresh succeeded: aAdded, aUpdated and aDeleted items. A 304 Not Modified answer gives 0, 0 and 0. |

## Methods

Delphi

```pascal
function Refresh: Boolean;
function RefreshAsync: Boolean;
function IsSubscriptionItem(aItem: TsgcPlannerItem): Boolean;
```

C++Builder

```cpp
bool __fastcall Refresh();
bool __fastcall RefreshAsync();
bool __fastcall IsSubscriptionItem(TsgcPlannerItem * aItem);
```

| Methods | Description |
| --- | --- |
| `Refresh` | Downloads and imports the feed in the calling (main) thread. False when Busy or on an error. |
| `RefreshAsync` | Starts a refresh in a worker thread and returns at once. The import and every event run in the main thread. False when Busy. |
| `IsSubscriptionItem` | True when aItem belongs to this subscription. |

## Method details

### Refresh

Downloads and imports the feed in the calling (main) thread. False when Busy or on an error.

```pascal
function Refresh: Boolean;
```

```cpp
bool __fastcall Refresh();
```

**Returns:** Boolean

### RefreshAsync

Starts a refresh in a worker thread and returns at once. The import and every event run in the main thread. False when Busy.

```pascal
function RefreshAsync: Boolean;
```

```cpp
bool __fastcall RefreshAsync();
```

**Returns:** Boolean

### IsSubscriptionItem

True when aItem belongs to this subscription.

```pascal
function IsSubscriptionItem(aItem: TsgcPlannerItem): Boolean;
```

```cpp
bool __fastcall IsSubscriptionItem(TsgcPlannerItem * aItem);
```

**Returns:** Boolean

