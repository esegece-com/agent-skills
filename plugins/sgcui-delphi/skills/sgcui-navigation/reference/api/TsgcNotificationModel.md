# TsgcNotificationModel

unit: sgcNavigation_Notification

Add `sgcNavigation_Notification` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```
{"version":1,"notifications":[
  {"id":"order-1001","title":"Order shipped","body":"Order 1001 left the warehouse.",
   "severity":"success","time":"2026-10-23T09:15:00.000Z","read":false,"group":"orders",
   "actions":[{"id":"track","caption":"Track"}]}]}
```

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

### Example

A model on a form for the orders of a shop: one notification per order with a Track button, the unread count in the caption, a live message from the server and the notifications kept in a file between sessions.

```pascal
uses
  Classes, SysUtils, Forms,
  sgcNavigation_Notification;

type
  TMainForm = class(TForm)
  private
    FModel: TsgcNotificationModel;
    procedure ModelAction(Sender: TObject; aItem: TsgcNotificationItem;
      const aActionId: string);
    procedure ModelUnreadCountChange(Sender: TObject);
  public
    procedure CreateModel;
    procedure OrderShipped(const aOrderId: string);
    procedure ServerMessage(const aText: string);
    procedure SaveNotifications;
    procedure LoadNotifications;
  end;

procedure TMainForm.CreateModel;
begin
  FModel := TsgcNotificationModel.Create(Self);
  // keep the newest 200 notifications
  FModel.MaxCount := 200;
  FModel.OnAction := ModelAction;
  FModel.OnUnreadCountChange := ModelUnreadCountChange;
end;

procedure TMainForm.OrderShipped(const aOrderId: string);
var
  oItem: TsgcNotificationItem;
begin
  // the order is the key: posting the same id again updates the notification
  oItem := FModel.Post('order-' + aOrderId, 'Order shipped',
    'Order ' + aOrderId + ' left the warehouse.', nsvSuccess, 'orders');
  oItem.Source := 'Warehouse';
  oItem.Url := 'https://shop.example.com/orders/' + aOrderId;
  if oItem.Actions.IndexOf('track') < 0 then
    oItem.Actions.Add('track', 'Track');
end;

procedure TMainForm.ModelAction(Sender: TObject; aItem: TsgcNotificationItem;
  const aActionId: string);
begin
  // a toast or inbox button; the item stays unread unless you mark it
  if aActionId = 'track' then
    FModel.MarkRead(aItem.Id);
end;

procedure TMainForm.ModelUnreadCountChange(Sender: TObject);
begin
  Caption := Format('Orders (%d unread)', [FModel.UnreadCount]);
end;

procedure TMainForm.ServerMessage(const aText: string);
begin
  // Registered edition, for example
  // {"type":"notification","op":"read","ids":["order-1001","order-1002"]}
  if not FModel.ApplyMessage(aText) then
    Caption := 'Message ignored';
end;

procedure TMainForm.SaveNotifications;
begin
  FModel.SaveToFile(ExtractFilePath(ParamStr(0)) + 'notifications.json');
end;

procedure TMainForm.LoadNotifications;
var
  vFile: string;
begin
  vFile := ExtractFilePath(ParamStr(0)) + 'notifications.json';
  if FileExists(vFile) then
    FModel.LoadFromFile(vFile);
end;
```

```cpp
#include <vcl.h>
#include "sgcNavigation_Notification.hpp"

class TMainForm : public TForm
{
private:
  TsgcNotificationModel *FModel;
  void __fastcall ModelAction(TObject *Sender, TsgcNotificationItem *aItem,
    const UnicodeString aActionId);
  void __fastcall ModelUnreadCountChange(TObject *Sender);
public:
  __fastcall TMainForm(TComponent *aOwner) : TForm(aOwner, 0) {}
  void CreateModel();
  void OrderShipped(const UnicodeString aOrderId);
  void ServerMessage(const UnicodeString aText);
  void SaveNotifications();
  void LoadNotifications();
};

void TMainForm::CreateModel()
{
  FModel = new TsgcNotificationModel(this);
  // keep the newest 200 notifications
  FModel->MaxCount = 200;
  FModel->OnAction = ModelAction;
  FModel->OnUnreadCountChange = ModelUnreadCountChange;
}

void TMainForm::OrderShipped(const UnicodeString aOrderId)
{
  // the order is the key: posting the same id again updates the notification
  TsgcNotificationItem *oItem = FModel->Post("order-" + aOrderId,
    "Order shipped", "Order " + aOrderId + " left the warehouse.",
    nsvSuccess, "orders");
  oItem->Source = "Warehouse";
  oItem->Url = "https://shop.example.com/orders/" + aOrderId;
  if (oItem->Actions->IndexOf("track") < 0)
    oItem->Actions->Add("track", "Track");
}

void __fastcall TMainForm::ModelAction(TObject *Sender,
  TsgcNotificationItem *aItem, const UnicodeString aActionId)
{
  // a toast or inbox button; the item stays unread unless you mark it
  if (aActionId == "track")
    FModel->MarkRead(aItem->Id);
}

void __fastcall TMainForm::ModelUnreadCountChange(TObject *Sender)
{
  Caption = "Orders (" + IntToStr(FModel->UnreadCount()) + " unread)";
}

void TMainForm::ServerMessage(const UnicodeString aText)
{
  // Registered edition, for example
  // {"type":"notification","op":"read","ids":["order-1001","order-1002"]}
  if (!FModel->ApplyMessage(aText))
    Caption = "Message ignored";
}

void TMainForm::SaveNotifications()
{
  FModel->SaveToFile(ExtractFilePath(ParamStr(0)) + "notifications.json");
}

void TMainForm::LoadNotifications()
{
  UnicodeString vFile = ExtractFilePath(ParamStr(0)) + "notifications.json";
  if (FileExists(vFile))
    FModel->LoadFromFile(vFile);
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Items: TsgcNotificationItems` | [TsgcNotificationItems](../types/TsgcNotificationItems.md) | `__property TsgcNotificationItems * Items;` | The notifications, in the order they were added. |
| `MaxCount: Integer` | `Integer` | `__property int MaxCount;` | The most notifications the model keeps. Above it the oldest read items go first, then the oldest unread ones; trimmed items raise no ncgDismissed. 0 is no limit. Default 500. |
| `KeepDismissed: Boolean` | `Boolean` | `__property bool KeepDismissed;` | Default False. When True, Dismiss keeps the item with Dismissed True instead of freeing it. Dismiss on an item that is already dismissed frees it, and MaxCount trims the dismissed items first. The toasts of an item close when it is dismissed. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` | TNotifyEvent. Once per change, or once per EndUpdate. |
| `OnNotification: TsgcNotificationEvent` | [TsgcNotificationEvent](../types/TsgcNotificationEvent.md) | `__property TsgcNotificationEvent OnNotification;` | TsgcNotificationEvent(Sender, aItem, aChange). Every item change, after the observers. |
| `OnUnreadCountChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnUnreadCountChange;` | TNotifyEvent. Only when the unread count changed, before the badge observers. |
| `OnAction: TsgcNotificationActionEvent` | [TsgcNotificationActionEvent](../types/TsgcNotificationActionEvent.md) | `__property TsgcNotificationActionEvent OnAction;` | TsgcNotificationActionEvent(Sender, aItem, aActionId). An action button of a toast or of an inbox row, or ExecuteAction. |
| `OnGetTime: TsgcNotificationGetTimeEvent` | [TsgcNotificationGetTimeEvent](../types/TsgcNotificationGetTimeEvent.md) | `__property TsgcNotificationGetTimeEvent OnGetTime;` | TsgcNotificationGetTimeEvent(Sender, var aTime). The UTC clock of Add, Post and a missing JSON time, and the reference day of the inbox. Default the current time. |

## Methods

Delphi

```pascal
procedure AddObserver(const aEvent: TsgcNotificationEvent);
procedure RemoveObserver(const aEvent: TsgcNotificationEvent);
function ObserverCount: Integer;
procedure BeginUpdate;
procedure EndUpdate;
function Add(const aTitle, aBody: string; aSeverity: TsgcNotificationSeverity = nsvInfo; const aGroup: string = ''): TsgcNotificationItem;
function Post(const aId, aTitle, aBody: string; aSeverity: TsgcNotificationSeverity = nsvInfo; const aGroup: string = ''): TsgcNotificationItem;
function Find(const aId: string): TsgcNotificationItem;
function MarkRead(const aId: string): Boolean;
function MarkUnread(const aId: string): Boolean;
procedure MarkAllRead;
function Dismiss(const aId: string): Boolean;
function Restore(const aId: string): Boolean;
procedure Clear;
procedure ExecuteAction(aItem: TsgcNotificationItem; const aActionId: string);
function UnreadCount: Integer;
function UnreadCountOf(const aGroup: string): Integer;
function HighestUnreadSeverity(out aSeverity: TsgcNotificationSeverity): Boolean;
function SaveToJSON: string;
procedure LoadFromJSON(const aJSON: string);
procedure SaveToStream(aStream: TStream);
procedure LoadFromStream(aStream: TStream);
procedure SaveToFile(const aFileName: string);
procedure LoadFromFile(const aFileName: string);
function ApplyMessage(const aJSON: string): Boolean;
function ApplyMessageNode(aNode: TsgcUIJSONNode): Boolean;
function ApplyLiveMessage(aNode: TsgcUIJSONNode): Boolean;
function BadgeCount: Integer;
procedure AddBadgeObserver(const aObserver: IsgcUIBadgeObserver);
procedure RemoveBadgeObserver(const aObserver: IsgcUIBadgeObserver);
```

C++Builder

```cpp
void __fastcall AddObserver(const TsgcNotificationEvent aEvent);
void __fastcall RemoveObserver(const TsgcNotificationEvent aEvent);
int __fastcall ObserverCount();
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
TsgcNotificationItem * __fastcall Add(const UnicodeString aTitle, const UnicodeString aBody, TsgcNotificationSeverity aSeverity = nsvInfo, const UnicodeString aGroup = '');
TsgcNotificationItem * __fastcall Post(const UnicodeString aId, const UnicodeString aTitle, const UnicodeString aBody, TsgcNotificationSeverity aSeverity = nsvInfo, const UnicodeString aGroup = '');
TsgcNotificationItem * __fastcall Find(const UnicodeString aId);
bool __fastcall MarkRead(const UnicodeString aId);
bool __fastcall MarkUnread(const UnicodeString aId);
void __fastcall MarkAllRead();
bool __fastcall Dismiss(const UnicodeString aId);
bool __fastcall Restore(const UnicodeString aId);
void __fastcall Clear();
void __fastcall ExecuteAction(TsgcNotificationItem * aItem, const UnicodeString aActionId);
int __fastcall UnreadCount();
int __fastcall UnreadCountOf(const UnicodeString aGroup);
bool __fastcall HighestUnreadSeverity(TsgcNotificationSeverity &aSeverity);
UnicodeString __fastcall SaveToJSON();
void __fastcall LoadFromJSON(const UnicodeString aJSON);
void __fastcall SaveToStream(TStream * aStream);
void __fastcall LoadFromStream(TStream * aStream);
void __fastcall SaveToFile(const UnicodeString aFileName);
void __fastcall LoadFromFile(const UnicodeString aFileName);
bool __fastcall ApplyMessage(const UnicodeString aJSON);
bool __fastcall ApplyMessageNode(TsgcUIJSONNode * aNode);
bool __fastcall ApplyLiveMessage(TsgcUIJSONNode * aNode);
int __fastcall BadgeCount();
void __fastcall AddBadgeObserver(const _di_IsgcUIBadgeObserver aObserver);
void __fastcall RemoveBadgeObserver(const _di_IsgcUIBadgeObserver aObserver);
```

| Methods | Description |
| --- | --- |
| `AddObserver` | Multicast observers of type TsgcNotificationEvent. Adding the same handler twice keeps one, and the last added is told first. |
| `RemoveObserver` | Multicast observers of type TsgcNotificationEvent. Adding the same handler twice keeps one, and the last added is told first. |
| `ObserverCount` | Multicast observers of type TsgcNotificationEvent. Adding the same handler twice keeps one, and the last added is told first. |
| `BeginUpdate` | Group many changes: OnChange, OnUnreadCountChange and the badge observers run once, at the last EndUpdate. |
| `EndUpdate` | Group many changes: OnChange, OnUnreadCountChange and the badge observers run once, at the last EndUpdate. |
| `Add` | A new unread notification with a new Id and the time now. aSeverity is nsvInfo and aGroup empty by default. Returns the item, to set more fields or add actions. |
| `Post` | An upsert by Id. An unknown Id adds a new notification (an empty aId gets a new Id); a known Id sets Title, Body, Severity and Group and keeps Read and Time. |
| `Find` | The item with this Id, nil when absent. |
| `MarkRead` | Change the read state. False for an unknown Id. |
| `MarkUnread` | Change the read state. False for an unknown Id. |
| `MarkAllRead` | Marks every item read: one ncgRead per changed item and one OnChange. |
| `Dismiss` | Raises ncgDismissed and frees the item. False for an unknown Id. With KeepDismissed True it sets Dismissed instead of freeing the item. |
| `Restore` | Restores a dismissed item. Returns a Boolean. |
| `Clear` | Removes every item (ncgCleared). |
| `ExecuteAction` | Raises OnAction. The toasts and the inbox call it for an action button. It does not mark the item read. |
| `UnreadCount` | The unread items, of the whole model or of one group. |
| `UnreadCountOf` | The unread items, of the whole model or of one group. |
| `HighestUnreadSeverity` | The highest severity of the unread items. False when every item is read. |
| `SaveToJSON` | The JSON document below. LoadFromJSON replaces the items in one update and raises EsgcUIJSONError on malformed JSON or a root that is not an object, leaving the model unchanged. |
| `LoadFromJSON` | The JSON document below. LoadFromJSON replaces the items in one update and raises EsgcUIJSONError on malformed JSON or a root that is not an object, leaving the model unchanged. |
| `SaveToStream` | The same document as UTF-8 without BOM. A BOM is skipped on load. |
| `LoadFromStream` | The same document as UTF-8 without BOM. A BOM is skipped on load. |
| `SaveToFile` | The same document as UTF-8 without BOM. A BOM is skipped on load. |
| `LoadFromFile` | The same document as UTF-8 without BOM. A BOM is skipped on load. |
| `ApplyMessage` | Registered edition only. Applies one live message, see below. ApplyMessage returns False, with the model unchanged, for text that is not JSON, another "type", an unknown "op", a missing key or an unknown id, and never raises. ApplyMessageNode takes an object already parsed with sgcUICore_JSON and may raise when one of your handlers raises. |
| `ApplyMessageNode` | Registered edition only. Applies one live message, see below. ApplyMessage returns False, with the model unchanged, for text that is not JSON, another "type", an unknown "op", a missing key or an unknown id, and never raises. ApplyMessageNode takes an object already parsed with sgcUICore_JSON and may raise when one of your handlers raises. |
| `BadgeCount` | IsgcUIBadgeSource: BadgeCount is the unread count, and the badge observers are told after OnUnreadCountChange. |
| `AddBadgeObserver` | IsgcUIBadgeSource: BadgeCount is the unread count, and the badge observers are told after OnUnreadCountChange. |
| `RemoveBadgeObserver` | IsgcUIBadgeSource: BadgeCount is the unread count, and the badge observers are told after OnUnreadCountChange. |

## Method details

### AddObserver

Multicast observers of type TsgcNotificationEvent. Adding the same handler twice keeps one, and the last added is told first.

```pascal
procedure AddObserver(const aEvent: TsgcNotificationEvent);
```

```cpp
void __fastcall AddObserver(const TsgcNotificationEvent aEvent);
```

### RemoveObserver

Multicast observers of type TsgcNotificationEvent. Adding the same handler twice keeps one, and the last added is told first.

```pascal
procedure RemoveObserver(const aEvent: TsgcNotificationEvent);
```

```cpp
void __fastcall RemoveObserver(const TsgcNotificationEvent aEvent);
```

### ObserverCount

Multicast observers of type TsgcNotificationEvent. Adding the same handler twice keeps one, and the last added is told first.

```pascal
function ObserverCount: Integer;
```

```cpp
int __fastcall ObserverCount();
```

### BeginUpdate

Group many changes: OnChange, OnUnreadCountChange and the badge observers run once, at the last EndUpdate.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Group many changes: OnChange, OnUnreadCountChange and the badge observers run once, at the last EndUpdate.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### Add

A new unread notification with a new Id and the time now. aSeverity is nsvInfo and aGroup empty by default. Returns the item, to set more fields or add actions.

```pascal
function Add(const aTitle, aBody: string; aSeverity: TsgcNotificationSeverity = nsvInfo; const aGroup: string = ''): TsgcNotificationItem;
```

```cpp
TsgcNotificationItem * __fastcall Add(const UnicodeString aTitle, const UnicodeString aBody, TsgcNotificationSeverity aSeverity = nsvInfo, const UnicodeString aGroup = '');
```

### Post

An upsert by Id. An unknown Id adds a new notification (an empty aId gets a new Id); a known Id sets Title, Body, Severity and Group and keeps Read and Time.

```pascal
function Post(const aId, aTitle, aBody: string; aSeverity: TsgcNotificationSeverity = nsvInfo; const aGroup: string = ''): TsgcNotificationItem;
```

```cpp
TsgcNotificationItem * __fastcall Post(const UnicodeString aId, const UnicodeString aTitle, const UnicodeString aBody, TsgcNotificationSeverity aSeverity = nsvInfo, const UnicodeString aGroup = '');
```

### Find

The item with this Id, nil when absent.

```pascal
function Find(const aId: string): TsgcNotificationItem;
```

```cpp
TsgcNotificationItem * __fastcall Find(const UnicodeString aId);
```

### MarkRead

Change the read state. False for an unknown Id.

```pascal
function MarkRead(const aId: string): Boolean;
```

```cpp
bool __fastcall MarkRead(const UnicodeString aId);
```

### MarkUnread

Change the read state. False for an unknown Id.

```pascal
function MarkUnread(const aId: string): Boolean;
```

```cpp
bool __fastcall MarkUnread(const UnicodeString aId);
```

### MarkAllRead

Marks every item read: one ncgRead per changed item and one OnChange.

```pascal
procedure MarkAllRead;
```

```cpp
void __fastcall MarkAllRead();
```

### Dismiss

Raises ncgDismissed and frees the item. False for an unknown Id. With KeepDismissed True it sets Dismissed instead of freeing the item.

```pascal
function Dismiss(const aId: string): Boolean;
```

```cpp
bool __fastcall Dismiss(const UnicodeString aId);
```

### Restore

Restores a dismissed item. Returns a Boolean.

```pascal
function Restore(const aId: string): Boolean;
```

```cpp
bool __fastcall Restore(const UnicodeString aId);
```

### Clear

Removes every item (ncgCleared).

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### ExecuteAction

Raises OnAction. The toasts and the inbox call it for an action button. It does not mark the item read.

```pascal
procedure ExecuteAction(aItem: TsgcNotificationItem; const aActionId: string);
```

```cpp
void __fastcall ExecuteAction(TsgcNotificationItem * aItem, const UnicodeString aActionId);
```

### UnreadCount

The unread items, of the whole model or of one group.

```pascal
function UnreadCount: Integer;
```

```cpp
int __fastcall UnreadCount();
```

### UnreadCountOf

The unread items, of the whole model or of one group.

```pascal
function UnreadCountOf(const aGroup: string): Integer;
```

```cpp
int __fastcall UnreadCountOf(const UnicodeString aGroup);
```

### HighestUnreadSeverity

The highest severity of the unread items. False when every item is read.

```pascal
function HighestUnreadSeverity(out aSeverity: TsgcNotificationSeverity): Boolean;
```

```cpp
bool __fastcall HighestUnreadSeverity(TsgcNotificationSeverity &aSeverity);
```

### SaveToJSON

The JSON document below. LoadFromJSON replaces the items in one update and raises EsgcUIJSONError on malformed JSON or a root that is not an object, leaving the model unchanged.

```pascal
function SaveToJSON: string;
```

```cpp
UnicodeString __fastcall SaveToJSON();
```

### LoadFromJSON

The JSON document below. LoadFromJSON replaces the items in one update and raises EsgcUIJSONError on malformed JSON or a root that is not an object, leaving the model unchanged.

```pascal
procedure LoadFromJSON(const aJSON: string);
```

```cpp
void __fastcall LoadFromJSON(const UnicodeString aJSON);
```

### SaveToStream

The same document as UTF-8 without BOM. A BOM is skipped on load.

```pascal
procedure SaveToStream(aStream: TStream);
```

```cpp
void __fastcall SaveToStream(TStream * aStream);
```

### LoadFromStream

The same document as UTF-8 without BOM. A BOM is skipped on load.

```pascal
procedure LoadFromStream(aStream: TStream);
```

```cpp
void __fastcall LoadFromStream(TStream * aStream);
```

### SaveToFile

The same document as UTF-8 without BOM. A BOM is skipped on load.

```pascal
procedure SaveToFile(const aFileName: string);
```

```cpp
void __fastcall SaveToFile(const UnicodeString aFileName);
```

### LoadFromFile

The same document as UTF-8 without BOM. A BOM is skipped on load.

```pascal
procedure LoadFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName);
```

### ApplyMessage

Registered edition only. Applies one live message, see below. ApplyMessage returns False, with the model unchanged, for text that is not JSON, another "type", an unknown "op", a missing key or an unknown id, and never raises. ApplyMessageNode takes an object already parsed with sgcUICore_JSON and may raise when one of your handlers raises.

```pascal
function ApplyMessage(const aJSON: string): Boolean;
```

```cpp
bool __fastcall ApplyMessage(const UnicodeString aJSON);
```

### ApplyMessageNode

Registered edition only. Applies one live message, see below. ApplyMessage returns False, with the model unchanged, for text that is not JSON, another "type", an unknown "op", a missing key or an unknown id, and never raises. ApplyMessageNode takes an object already parsed with sgcUICore_JSON and may raise when one of your handlers raises.

```pascal
function ApplyMessageNode(aNode: TsgcUIJSONNode): Boolean;
```

```cpp
bool __fastcall ApplyMessageNode(TsgcUIJSONNode * aNode);
```

### BadgeCount

IsgcUIBadgeSource: BadgeCount is the unread count, and the badge observers are told after OnUnreadCountChange.

```pascal
function BadgeCount: Integer;
```

```cpp
int __fastcall BadgeCount();
```

### AddBadgeObserver

IsgcUIBadgeSource: BadgeCount is the unread count, and the badge observers are told after OnUnreadCountChange.

```pascal
procedure AddBadgeObserver(const aObserver: IsgcUIBadgeObserver);
```

```cpp
void __fastcall AddBadgeObserver(const _di_IsgcUIBadgeObserver aObserver);
```

### RemoveBadgeObserver

IsgcUIBadgeSource: BadgeCount is the unread count, and the badge observers are told after OnUnreadCountChange.

```pascal
procedure RemoveBadgeObserver(const aObserver: IsgcUIBadgeObserver);
```

```cpp
void __fastcall RemoveBadgeObserver(const _di_IsgcUIBadgeObserver aObserver);
```

