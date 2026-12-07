# TsgcNotificationModel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation
host: none (model, shared by every host)
delphi: TsgcNotificationModel (unit sgcNavigation_Notification)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Notification. **Package:** sgcNavigation (runtime), on the **SGC Navigation** palette page. .NET: TsgcNotificationModel.

The notification model is a non visual component that keeps the notifications of one user: title, body, severity, UTC time, read state, group, source, actor, url, image and action buttons. It counts the unread notifications, marks them read, dismisses them, tells its observers about every change and saves and loads them as JSON. The model is framework neutral and draws nothing: TsgcVCLToastManager and TsgcFMXToastManager show its new notifications as toasts, TsgcVCLNotificationInbox and TsgcFMXNotificationInbox list them, and a toolbar item shows the unread count through TsgcToolbarBadgeLink, because the model is a badge source (IsgcUIBadgeSource of sgcUICore). See Notifications for the whole picture.

The model is in every edition of sgcNavigation, Community included. ApplyMessage, ApplyMessageNode and the live target (IsgcUILiveTarget and its ApplyLiveMessage method) are part of the Registered edition only, see Editions.

The model is used from the main thread only. A socket or a worker thread queues to the main thread before it calls the model; the live sources of sgcUICoreWS already do this, see Live Sources.

### TsgcNotificationItem

Items holds one TsgcNotificationItem per notification. Every setter changes the model only when the value differs, and the change reaches the views at once.

| Property | Type | Description |
| --- | --- | --- |
| Id | string | The stable key, case sensitive. Add gives a new notification a 32 digit hex Id (sgcNotificationNewId). |
| Title | string | The first line of a toast and of an inbox row. |
| Body | string | Plain text. |
| Severity | TsgcNotificationSeverity | nsvInfo (default), nsvSuccess, nsvWarning or nsvError. It picks the glyph and the accent colour, the info, success, warning and error colours of the theme. |
| Time | TDateTime | UTC. LocalTime returns it in the local time zone. Add and Post set it from OnGetTime, else from the clock. |
| Read | Boolean | Default False. Setting it raises ncgRead or ncgUnread. |
| Dismissed | Boolean | Default False. A dismissed item does not count as unread. |
| CanDismiss | Boolean | Default True. False hides the X of the row and the Delete key ignores the item. Model.Dismiss from code still works. |
| Group | string | The category key. The inbox filters by it, and TsgcNotificationPreferences matches it with the Name of a category. |
| Source | string | The origin: a module, a service or a host name. |
| ActorId | string | Optional. The Id of a user of the presence model. |
| Url | string | Data for your application. The library never opens it. |
| ImageIndex | Integer | An index in the Images of the toast manager or the inbox. Default -1, the severity glyph. |
| Actions | TsgcNotificationActions | The action buttons, each a TsgcNotificationAction with Id and Caption. Actions.Add(aId, aCaption) adds one, Actions.IndexOf(aId) finds one (case sensitive, -1 when absent). Toasts and inbox rows show the first two. |

Items.Find(aId) and Items.IndexOf(aId) look up an item by Id. Items.Add adds a blank item; use Add or Post of the model to add notifications.

### JSON document

SaveToJSON writes an object with "version" (1) and the "notifications" array. Each notification writes id, title, body, severity, time, read, group, source, actorId, url, imageIndex and actions (an array of objects with id and caption) in this order. Empty strings, imageIndex -1 and empty actions are not written. Severity is "info", "success", "warning" or "error", and time is ISO 8601 in UTC. Load ignores unknown keys, takes an unknown severity as info and a missing time as now, and skips an entry without id. The keys "dismissed" and "canDismiss" are written when they are not the default.

### Live messages

Registered edition only. ApplyMessage takes one JSON object whose "type" is "notification" and whose "op" is one of these:

| op | Keys | Effect |
| --- | --- | --- |
| add | notification | An upsert: a new notification, or a known id replaced in full. |
| update | notification | Merges the keys present into a known id. An unknown id returns False. |
| remove | id or ids | Dismisses the notifications. |
| read | id, ids or "all": true | Marks the notifications read, or every notification. |
| unread | id or ids | Marks the notifications unread. |
| snapshot | notifications | Replaces every notification with the array, in one update. |

The notification object has the keys of the JSON document. A server feeds these messages through a WebSocket, MQTT or SSE live source of sgcUICoreWS bound to the model, see Notification Live Messages and Live Sources.

### Routines

| Routine | Description |
| --- | --- |
| sgcNotificationSeverityId(aSeverity) | 'info', 'success', 'warning' or 'error', not translated. CS_NOTIFICATION_SEVERITY holds the same strings. |
| sgcNotificationSeverityFromId(aId, var aSeverity) | The reverse. False, with aSeverity unchanged, for an unknown id. |
| sgcNotificationSeverityText(aSeverity) | The translated name of the severity. |
| sgcNotificationNewId | 32 lower case hex digits. |
| sgcNotificationSeverityColor(aTheme, aSeverity) | The info, success, warning or error colour of the theme. |

### .NET

The .NET class is **TsgcNotificationModel**, a Component that implements IsgcUIBadgeSource, with TsgcNotificationItem, TsgcNotificationAction and the static class sgcNavigation_Notification for the routines, in the esegece.sgcNavigation namespace. ApplyMessage is not in the Community build. See .NET Classes.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcNotificationItems Items { get; }` | [TsgcNotificationItems](../types/TsgcNotificationItems.md) | The notifications, in the order they were added. |
| `int MaxCount { get; set; }` | `int` | The most notifications the model keeps. Above it the oldest read items go first, then the oldest unread ones; trimmed items raise no ncgDismissed. 0 is no limit. Default 500. |
| `TsgcNotificationActionEvent OnAction { get; set; }` | [TsgcNotificationActionEvent](../types/TsgcNotificationActionEvent.md) | TsgcNotificationActionEvent(Sender, aItem, aActionId). An action button of a toast or of an inbox row, or ExecuteAction. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | TNotifyEvent. Once per change, or once per EndUpdate. |
| `TsgcNotificationGetTimeEvent OnGetTime { get; set; }` | [TsgcNotificationGetTimeEvent](../types/TsgcNotificationGetTimeEvent.md) | TsgcNotificationGetTimeEvent(Sender, var aTime). The UTC clock of Add, Post and a missing JSON time, and the reference day of the inbox. Default the current time. |
| `TsgcNotificationEvent OnNotification { get; set; }` | [TsgcNotificationEvent](../types/TsgcNotificationEvent.md) | TsgcNotificationEvent(Sender, aItem, aChange). Every item change, after the observers. |
| `TsgcUINotifyEvent OnUnreadCountChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | TNotifyEvent. Only when the unread count changed, before the badge observers. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcNotificationItem Add(string aTitle, string aBody, TsgcNotificationSeverity aSeverity, string aGroup)` | [TsgcNotificationItem](../types/TsgcNotificationItem.md) | A new unread notification with a new Id and the time now. aSeverity is nsvInfo and aGroup empty by default. Returns the item, to set more fields or add actions. |
| `void AddBadgeObserver(IsgcUIBadgeObserver aObserver)` | `void` | IsgcUIBadgeSource: BadgeCount is the unread count, and the badge observers are told after OnUnreadCountChange. |
| `void AddObserver(TsgcNotificationEvent aEvent)` | `void` | Multicast observers of type TsgcNotificationEvent. Adding the same handler twice keeps one, and the last added is told first. |
| `bool ApplyLiveMessage(TsgcUIJSONNode aNode)` | `bool` | |
| `bool ApplyMessage(string aJSON)` | `bool` | Registered edition only. Applies one live message, see below. ApplyMessage returns False, with the model unchanged, for text that is not JSON, another "type", an unknown "op", a missing key or an unknown id, and never raises. ApplyMessageNode takes an object already parsed with sgcUICore_JSON and may raise when one of your handlers raises. |
| `bool ApplyMessageNode(TsgcUIJSONNode aNode)` | `bool` | Registered edition only. Applies one live message, see below. ApplyMessage returns False, with the model unchanged, for text that is not JSON, another "type", an unknown "op", a missing key or an unknown id, and never raises. ApplyMessageNode takes an object already parsed with sgcUICore_JSON and may raise when one of your handlers raises. |
| `int BadgeCount()` | `int` | IsgcUIBadgeSource: BadgeCount is the unread count, and the badge observers are told after OnUnreadCountChange. |
| `void BeginUpdate()` | `void` | Group many changes: OnChange, OnUnreadCountChange and the badge observers run once, at the last EndUpdate. |
| `void Clear()` | `void` | Removes every item (ncgCleared). |
| `bool Dismiss(string aId)` | `bool` | Raises ncgDismissed and frees the item. False for an unknown Id. With KeepDismissed True it sets Dismissed instead of freeing the item. |
| `void EndUpdate()` | `void` | Group many changes: OnChange, OnUnreadCountChange and the badge observers run once, at the last EndUpdate. |
| `void ExecuteAction(TsgcNotificationItem aItem, string aActionId)` | `void` | Raises OnAction. The toasts and the inbox call it for an action button. It does not mark the item read. |
| `TsgcNotificationItem Find(string aId)` | [TsgcNotificationItem](../types/TsgcNotificationItem.md) | The item with this Id, nil when absent. |
| `bool HighestUnreadSeverity(out TsgcNotificationSeverity aSeverity)` | `bool` | The highest severity of the unread items. False when every item is read. |
| `void LoadFromFile(string aFileName)` | `void` | The same document as UTF-8 without BOM. A BOM is skipped on load. |
| `void LoadFromJSON(string aJSON)` | `void` | The JSON document below. LoadFromJSON replaces the items in one update and raises EsgcUIJSONError on malformed JSON or a root that is not an object, leaving the model unchanged. |
| `void LoadFromStream(Stream aStream)` | `void` | The same document as UTF-8 without BOM. A BOM is skipped on load. |
| `void MarkAllRead()` | `void` | Marks every item read: one ncgRead per changed item and one OnChange. |
| `bool MarkRead(string aId)` | `bool` | Change the read state. False for an unknown Id. |
| `bool MarkUnread(string aId)` | `bool` | Change the read state. False for an unknown Id. |
| `int ObserverCount()` | `int` | Multicast observers of type TsgcNotificationEvent. Adding the same handler twice keeps one, and the last added is told first. |
| `TsgcNotificationItem Post(string aId, string aTitle, string aBody, TsgcNotificationSeverity aSeverity, string aGroup)` | [TsgcNotificationItem](../types/TsgcNotificationItem.md) | An upsert by Id. An unknown Id adds a new notification (an empty aId gets a new Id); a known Id sets Title, Body, Severity and Group and keeps Read and Time. |
| `void RemoveBadgeObserver(IsgcUIBadgeObserver aObserver)` | `void` | IsgcUIBadgeSource: BadgeCount is the unread count, and the badge observers are told after OnUnreadCountChange. |
| `void RemoveObserver(TsgcNotificationEvent aEvent)` | `void` | Multicast observers of type TsgcNotificationEvent. Adding the same handler twice keeps one, and the last added is told first. |
| `void SaveToFile(string aFileName)` | `void` | The same document as UTF-8 without BOM. A BOM is skipped on load. |
| `string SaveToJSON()` | `string` | The JSON document below. LoadFromJSON replaces the items in one update and raises EsgcUIJSONError on malformed JSON or a root that is not an object, leaving the model unchanged. |
| `void SaveToStream(Stream aStream)` | `void` | The same document as UTF-8 without BOM. A BOM is skipped on load. |
| `int UnreadCount()` | `int` | The unread items, of the whole model or of one group. |
| `int UnreadCountOf(string aGroup)` | `int` | The unread items, of the whole model or of one group. |

