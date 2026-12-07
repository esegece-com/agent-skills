# TsgcDashboardActivityModel

unit: sgcDashboard_Activity

Add `sgcDashboard_Activity` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboard_Activity. **Package:** sgcDashboard (runtime), on the **SGC Dashboard** palette page. .NET: TsgcDashboardActivityModel (a Component) in the esegece.sgcDashboard namespace.

The non-visual model of the activity feed and audit trail: who did what to what and when, with the before and after value of every changed field. One model is shared by any number of activity feeds, audit trails, activity tiles and audit tiles, on VCL and on FireMonkey.

Items are sorted by Time (UTC) and then by insertion order: Items[0] is the oldest item and the last item is the newest. MaxItems drops the oldest items. An Id is unique in the model and case sensitive; an item added with an empty Id gets 'a' followed by a serial number. The model is used from the main thread only.

The model is in every edition of sgcDashboard, Community included. ApplyMessage, ApplyMessageNode and the live target (IsgcUILiveTarget, ApplyLiveMessage) are part of the Registered edition only, see Live Activity Messages and Editions.

### Items

Each item is a **TsgcDashboardActivity** (TPersistent). Its setters do not notify the views: change an item that is already in a model inside BeginUpdate and EndUpdate, or call Changed(aItem) afterwards.

| Property | Type | Description |
| --- | --- | --- |
| Id | string | Unique in the model, case sensitive. |
| Time | TDateTime | UTC. 0 when the item is added takes the model clock (NowUTC). |
| ActorId | string | The Id of the user in the presence model of Presence. |
| ActorName, ActorInitials | string | The fallback name and initials when the presence user is unknown. Empty initials are computed from the shown name. |
| Verb | string | The action, a key into Verbs, for example created, updated or deleted. |
| ObjectId, ObjectType, ObjectName | string | The target of the action. ObjectType is what FilterObjectType of a view compares, ObjectName is the text shown. |
| IconIndex | Integer | An index into the Images of the view. -1 (the default) uses the icon of the verb. |
| Details | string | A free text shown below the item. |
| Source | string | Audit: the IP address, device or service. |
| Outcome | string | Audit: success, ok, allowed and granted are painted as a success; failed, fail, error, denied and rejected as a failure; any other text is neutral (sgcDashboardActivityOutcomeKind). |
| Changes | TsgcDashboardActivityChanges | Audit: the changed fields. Each TsgcDashboardActivityChange has Field, Caption (empty shows Field), OldValue and NewValue. Changes.Add(aField, aOldValue, aNewValue) adds one. |
| Data | Pointer | Public. Application data, never saved. |
| Model | TsgcDashboardActivityModel | Public, read only. The model that owns the item, nil before it is added. |

### Verbs

Verbs is a collection of **TsgcDashboardActivityVerb**, component configuration that is saved in the form, not in the JSON file. **Key** is matched against the Verb of an item without case, **Caption** is the text shown (empty shows Key), **IconIndex** is the icon of the items of the verb (-1 by default, then a coloured dot is painted) and **Color** is the colour of the dot (0, the default, is the theme accent). Verbs.Find(aKey) returns the verb of a key, or nil. An item whose verb is not in the collection shows its key.

### JSON file

SaveToJSON writes an object with `version` (1), `hasOlder` and the `items` array, oldest first. The members of an item are written in this order: id, time (ISO 8601 UTC), actorId, actorName, actorInitials, verb, objectId, objectType, objectName, icon, details, source, outcome and changes (an array of objects with field, caption, old and new). Empty strings, icon -1 and an empty changes list are not written, and a missing member reads as the default. The same file loads in the .NET model.

```
{"version":1,"hasOlder":true,"items":[
 {"id":"a17","time":"2026-10-23T09:15:00.000Z","actorId":"u2","actorName":"Anna Lopez",
  "verb":"updated","objectId":"INV-17","objectType":"invoice","objectName":"Invoice INV-17",
  "source":"10.0.0.4","outcome":"success",
  "changes":[{"field":"dueDate","caption":"Due date","old":"2026-11-01","new":"2026-11-15"}]}]}
```

### Routines

| Routine | Description |
| --- | --- |
| sgcDashboardActivityAgeSeconds(aTimeUTC, aNowUTC) | Whole seconds from aTimeUTC to aNowUTC. A negative age is 0. |
| sgcDashboardActivityRelativeText(aSeconds, aLocale) | "just now" under 60 seconds, then minutes under an hour, hours under a day, then days, in the active sgcUI language and plural aware. aLocale picks the plural rule, empty is the active language. |
| sgcDashboardActivityPluralForm(aLocale, aCount) | 0 one, 1 few, 2 other. en, de, es, it, nl and br: one when n is 1. fr: one when n is 0 or 1. pl: one when n is 1, few when n mod 10 is 2 to 4 and n mod 100 is not 12 to 14, else other. ja, ko, zh and tr: always other. |
| sgcDashboardActivityPluralText(aOne, aFew, aOther, aCount, aLocale) | The resource string of the plural form, formatted with aCount. |
| sgcDashboardActivityOutcomeKind(aOutcome) | daoSuccess, daoFailure, daoNone (empty) or daoNeutral, without case and trimmed. |

### Example

A model with two verbs, a new item, an audit entry with a changed field, a synchronous page of older items and a file round trip:

```pascal
uses
  Classes, SysUtils,
  sgcDashboard_Activity;

type
  TActivityPager = class
  public
    procedure LoadOlder(Sender: TObject; const aOldestTime: TDateTime;
      const aOldestId: string; var aHasMore: Boolean);
  end;

function CreateActivityModel(aOwner: TComponent;
  aPager: TActivityPager): TsgcDashboardActivityModel;
var
  oVerb: TsgcDashboardActivityVerb;
  oItem: TsgcDashboardActivity;
begin
  Result := TsgcDashboardActivityModel.Create(aOwner);
  // a layout finds the model of a tile by this name
  Result.Name := 'ActivityModel';
  Result.MaxItems := 5000;
  // the caption and the colour (ARGB) of each verb key
  oVerb := Result.Verbs.Add;
  oVerb.Key := 'created';
  oVerb.Caption := 'created';
  oVerb.Color := $FF2E7D32;
  oVerb := Result.Verbs.Add;
  oVerb.Key := 'updated';
  oVerb.Caption := 'updated';
  // a new item at the model clock, appended as the newest
  Result.Add('u1', 'created', 'Invoice INV-18');
  // an audit entry with its own time, source, outcome and changes
  oItem := TsgcDashboardActivity.Create;
  oItem.Id := 'a17';
  oItem.Time := EncodeDate(2026, 10, 23) + EncodeTime(9, 15, 0, 0);
  oItem.ActorId := 'u2';
  oItem.ActorName := 'Anna Lopez';
  oItem.Verb := 'updated';
  oItem.ObjectType := 'invoice';
  oItem.ObjectId := 'INV-17';
  oItem.ObjectName := 'Invoice INV-17';
  oItem.Source := '10.0.0.4';
  oItem.Outcome := 'success';
  oItem.Changes.Add('dueDate', '2026-11-01', '2026-11-15').Caption :=
    'Due date';
  // the model owns the item and inserts it by Time
  Result.AddActivity(oItem);
  // older items are loaded on demand
  Result.OnLoadOlder := aPager.LoadOlder;
  Result.HasOlder := True;
end;

procedure TActivityPager.LoadOlder(Sender: TObject;
  const aOldestTime: TDateTime; const aOldestId: string;
  var aHasMore: Boolean);
var
  oModel: TsgcDashboardActivityModel;
  oItem: TsgcDashboardActivity;
begin
  oModel := Sender as TsgcDashboardActivityModel;
  // one page older than aOldestTime, read from a database for example
  oItem := TsgcDashboardActivity.Create;
  oItem.Time := aOldestTime - 1;
  oItem.ActorName := 'System';
  oItem.Verb := 'created';
  oItem.ObjectName := 'Archive 2025';
  oModel.AddActivity(oItem);
  // no more pages: the "load older" row goes away
  aHasMore := False;
end;

procedure SaveAndReload(aModel: TsgcDashboardActivityModel;
  const aFileName: string);
begin
  // UTF-8 without BOM, the oldest item first
  aModel.SaveToFile(aFileName);
  // replaces every item and raises one dakReset
  aModel.LoadFromFile(aFileName);
end;
```

```cpp
#include "sgcDashboard_Activity.hpp"

class TActivityPager : public TObject
{
public:
  void __fastcall LoadOlder(TObject *Sender, const TDateTime aOldestTime,
    const UnicodeString aOldestId, bool &aHasMore);
};

TsgcDashboardActivityModel* CreateActivityModel(TComponent *aOwner,
  TActivityPager *aPager)
{
  TsgcDashboardActivityModel *oModel = new TsgcDashboardActivityModel(aOwner);
  // a layout finds the model of a tile by this name
  oModel->Name = "ActivityModel";
  oModel->MaxItems = 5000;
  // the caption and the colour (ARGB) of each verb key
  TsgcDashboardActivityVerb *oVerb = oModel->Verbs->Add();
  oVerb->Key = "created";
  oVerb->Caption = "created";
  oVerb->Color = 0xFF2E7D32;
  oVerb = oModel->Verbs->Add();
  oVerb->Key = "updated";
  oVerb->Caption = "updated";
  // a new item at the model clock, appended as the newest
  oModel->Add("u1", "created", "Invoice INV-18");
  // an audit entry with its own time, source, outcome and changes
  TsgcDashboardActivity *oItem = new TsgcDashboardActivity();
  oItem->Id = "a17";
  oItem->Time = EncodeDate(2026, 10, 23) + EncodeTime(9, 15, 0, 0);
  oItem->ActorId = "u2";
  oItem->ActorName = "Anna Lopez";
  oItem->Verb = "updated";
  oItem->ObjectType = "invoice";
  oItem->ObjectId = "INV-17";
  oItem->ObjectName = "Invoice INV-17";
  oItem->Source = "10.0.0.4";
  oItem->Outcome = "success";
  oItem->Changes->Add("dueDate", "2026-11-01", "2026-11-15")->Caption =
    "Due date";
  // the model owns the item and inserts it by Time
  oModel->AddActivity(oItem);
  // older items are loaded on demand
  oModel->OnLoadOlder = aPager->LoadOlder;
  oModel->HasOlder = true;
  return oModel;
}

void __fastcall TActivityPager::LoadOlder(TObject *Sender,
  const TDateTime aOldestTime, const UnicodeString aOldestId,
  bool &aHasMore)
{
  TsgcDashboardActivityModel *oModel =
    dynamic_cast<TsgcDashboardActivityModel*>(Sender);
  // one page older than aOldestTime, read from a database for example
  TsgcDashboardActivity *oItem = new TsgcDashboardActivity();
  oItem->Time = aOldestTime - 1.0;
  oItem->ActorName = "System";
  oItem->Verb = "created";
  oItem->ObjectName = "Archive 2025";
  oModel->AddActivity(oItem);
  // no more pages: the "load older" row goes away
  aHasMore = false;
}

void SaveAndReload(TsgcDashboardActivityModel *aModel,
  const UnicodeString aFileName)
{
  // UTF-8 without BOM, the oldest item first
  aModel->SaveToFile(aFileName);
  // replaces every item and raises one dakReset
  aModel->LoadFromFile(aFileName);
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Count: Integer (read-only)` | `Integer` | `__property int Count /* read-only */;` | Public. The items, index 0 the oldest. |
| `Items[aIndex: Integer]: TsgcDashboardActivity (read-only)` | [TsgcDashboardActivity](../types/TsgcDashboardActivity.md) | `__property TsgcDashboardActivity * Items[aIndex: Integer] /* read-only */;` | Public. The items, index 0 the oldest. |
| `HasOlder: Boolean` | `Boolean` | `__property bool HasOlder;` | Public. True shows the "load older" row at the end of the views. |
| `LoadingOlder: Boolean (read-only)` | `Boolean` | `__property bool LoadingOlder /* read-only */;` | Public, read only. True between BeginLoadOlder and EndLoadOlder. |
| `UpdateCount: Integer (read-only)` | `Integer` | `__property int UpdateCount /* read-only */;` | Public, read only. The BeginUpdate depth. |
| `MaxItems: Integer` | `Integer` | `__property int MaxItems;` | The most items kept, 10000 by default. The oldest items are dropped. 0 or less is unlimited. |
| `Verbs: TsgcDashboardActivityVerbs` | [TsgcDashboardActivityVerbs](../types/TsgcDashboardActivityVerbs.md) | `__property TsgcDashboardActivityVerbs * Verbs;` | The verbs, see above. |
| `Presence: TsgcUIPresenceModel` | [TsgcUIPresenceModel](../types/TsgcUIPresenceModel.md) | `__property TsgcUIPresenceModel * Presence;` | The users of the actors: name, initials, avatar colour and presence dot. nil shows the fallback names and initials only. A change of a presence user repaints the views without rebuilding them. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnChange: TsgcDashboardActivityChangeEvent` | [TsgcDashboardActivityChangeEvent](../types/TsgcDashboardActivityChangeEvent.md) | `__property TsgcDashboardActivityChangeEvent OnChange;` | TsgcDashboardActivityChangeEvent. aKind is dakAdd, dakUpdate, dakRemove or dakReset. aItem is nil for dakReset; for dakRemove it is valid during the call and freed after it. Paging state (HasOlder, LoadingOlder) and verb changes raise dakReset. |
| `OnLoadOlder: TsgcDashboardActivityLoadOlderEvent` | [TsgcDashboardActivityLoadOlderEvent](../types/TsgcDashboardActivityLoadOlderEvent.md) | `__property TsgcDashboardActivityLoadOlderEvent OnLoadOlder;` | TsgcDashboardActivityLoadOlderEvent. Asks for the items older than the oldest one. aHasMore enters as True: a synchronous handler adds the items and sets it, an asynchronous one calls BeginLoadOlder now and EndLoadOlder when the page arrives. |
| `OnGetNow: TsgcDashboardActivityGetNowEvent` | [TsgcDashboardActivityGetNowEvent](../types/TsgcDashboardActivityGetNowEvent.md) | `__property TsgcDashboardActivityGetNowEvent OnGetNow;` | TsgcDashboardActivityGetNowEvent. Replaces the clock, for tests. |

## Methods

Delphi

```pascal
function NowUTC: TDateTime;
function Add(const aActorId, aVerb, aObjectName: string): TsgcDashboardActivity;
function AddActivity(aItem: TsgcDashboardActivity): TsgcDashboardActivity;
function IndexOf(aItem: TsgcDashboardActivity): Integer;
function IndexOfId(const aId: string): Integer;
function FindById(const aId: string): TsgcDashboardActivity;
procedure Delete(aIndex: Integer);
function RemoveById(const aId: string): Boolean;
procedure Clear;
procedure Changed(aItem: TsgcDashboardActivity);
procedure BeginUpdate;
procedure EndUpdate;
procedure RegisterView(aView: TObject; const aOnChange: TsgcDashboardActivityChangeEvent; const aOnActors: TNotifyEvent = nil);
procedure UnregisterView(aView: TObject);
function FindActor(aItem: TsgcDashboardActivity): TsgcUIPresenceCustomUser;
function ResolveActorName(aItem: TsgcDashboardActivity): string;
function ResolveActorInitials(aItem: TsgcDashboardActivity): string;
function ResolveActorColor(aItem: TsgcDashboardActivity; const aDef: TsgcUIThemeDef): TsgcUIColor;
procedure RequestOlder;
procedure BeginLoadOlder;
procedure EndLoadOlder(aHasMore: Boolean);
function SaveToJSON: string;
procedure LoadFromJSON(const aJSON: string);
procedure SaveToStream(aStream: TStream);
procedure LoadFromStream(aStream: TStream);
procedure SaveToFile(const aFileName: string);
procedure LoadFromFile(const aFileName: string);
function ApplyMessage(const aJSON: string): Boolean;
function ApplyMessageNode(aNode: TsgcUIJSONNode): Boolean;
function ApplyLiveMessage(aNode: TsgcUIJSONNode): Boolean;
```

C++Builder

```cpp
System::TDateTime __fastcall NowUTC();
TsgcDashboardActivity * __fastcall Add(const UnicodeString aActorId, const UnicodeString aVerb, const UnicodeString aObjectName);
TsgcDashboardActivity * __fastcall AddActivity(TsgcDashboardActivity * aItem);
int __fastcall IndexOf(TsgcDashboardActivity * aItem);
int __fastcall IndexOfId(const UnicodeString aId);
TsgcDashboardActivity * __fastcall FindById(const UnicodeString aId);
void __fastcall Delete(int aIndex);
bool __fastcall RemoveById(const UnicodeString aId);
void __fastcall Clear();
void __fastcall Changed(TsgcDashboardActivity * aItem);
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall RegisterView(TObject * aView, const TsgcDashboardActivityChangeEvent aOnChange, const TNotifyEvent aOnActors = nil);
void __fastcall UnregisterView(TObject * aView);
TsgcUIPresenceCustomUser * __fastcall FindActor(TsgcDashboardActivity * aItem);
UnicodeString __fastcall ResolveActorName(TsgcDashboardActivity * aItem);
UnicodeString __fastcall ResolveActorInitials(TsgcDashboardActivity * aItem);
TsgcUIColor __fastcall ResolveActorColor(TsgcDashboardActivity * aItem, const TsgcUIThemeDef &aDef);
void __fastcall RequestOlder();
void __fastcall BeginLoadOlder();
void __fastcall EndLoadOlder(bool aHasMore);
UnicodeString __fastcall SaveToJSON();
void __fastcall LoadFromJSON(const UnicodeString aJSON);
void __fastcall SaveToStream(TStream * aStream);
void __fastcall LoadFromStream(TStream * aStream);
void __fastcall SaveToFile(const UnicodeString aFileName);
void __fastcall LoadFromFile(const UnicodeString aFileName);
bool __fastcall ApplyMessage(const UnicodeString aJSON);
bool __fastcall ApplyMessageNode(TsgcUIJSONNode * aNode);
bool __fastcall ApplyLiveMessage(TsgcUIJSONNode * aNode);
```

| Methods | Description |
| --- | --- |
| `NowUTC` | The model clock: the current UTC time, then OnGetNow. |
| `Add` | A new item at the model clock, appended as the newest. Returns the item. |
| `AddActivity` | Takes ownership of aItem and inserts it by Time. When its Id is already in the model, the existing item takes the values (dakUpdate) and aItem is freed. Returns the item in the model, or nil when the model is full and aItem is older than every item (aItem is freed). |
| `IndexOf` | Finds an item. The Id lookup is a hash, not a scan. |
| `IndexOfId` | Finds an item. The Id lookup is a hash, not a scan. |
| `FindById` | Finds an item. The Id lookup is a hash, not a scan. |
| `Delete` | Removes items. RemoveById returns False when the Id is unknown. |
| `RemoveById` | Removes items. RemoveById returns False when the Id is unknown. |
| `Clear` | Removes items. RemoveById returns False when the Id is unknown. |
| `Changed` | Sorts the item again when its Time changed and raises dakUpdate. |
| `BeginUpdate` | Groups changes. dakRemove is still raised for each item, every other change becomes one dakReset at the last EndUpdate, where the order is settled and MaxItems is applied. |
| `EndUpdate` | Groups changes. dakRemove is still raised for each item, every other change becomes one dakReset at the last EndUpdate, where the order is settled and MaxItems is applied. |
| `RegisterView` | Used by the views and the tiles: their change handler runs before OnChange. |
| `UnregisterView` | Used by the views and the tiles: their change handler runs before OnChange. |
| `FindActor` | The presence user of the actor, nil without Presence or when the user is unknown. |
| `ResolveActorName` | What a view shows for the actor: the presence user, else ActorName and ActorInitials, else the "Unknown user" text and initials computed from the name. The colour is the presence user Color when not 0, else a colour of the theme palette picked by a hash of ActorId (of ActorName when ActorId is empty). |
| `ResolveActorInitials` | What a view shows for the actor: the presence user, else ActorName and ActorInitials, else the "Unknown user" text and initials computed from the name. The colour is the presence user Color when not 0, else a colour of the theme palette picked by a hash of ActorId (of ActorName when ActorId is empty). |
| `ResolveActorColor` | What a view shows for the actor: the presence user, else ActorName and ActorInitials, else the "Unknown user" text and initials computed from the name. The colour is the presence user Color when not 0, else a colour of the theme palette picked by a hash of ActorId (of ActorName when ActorId is empty). |
| `RequestOlder` | Raises OnLoadOlder, unless LoadingOlder is True, HasOlder is False or a request is running. The views call it from the "load older" row. |
| `BeginLoadOlder` | An asynchronous page: BeginLoadOlder shows the loading row, EndLoadOlder sets HasOlder to aHasMore. |
| `EndLoadOlder` | An asynchronous page: BeginLoadOlder shows the loading row, EndLoadOlder sets HasOlder to aHasMore. |
| `SaveToJSON` | The JSON document below. LoadFromJSON raises EsgcUIJSONError on malformed JSON or a root that is not an object and then leaves the items unchanged, else it replaces every item (dakReset). |
| `LoadFromJSON` | The JSON document below. LoadFromJSON raises EsgcUIJSONError on malformed JSON or a root that is not an object and then leaves the items unchanged, else it replaces every item (dakReset). |
| `SaveToStream` | The same document as UTF-8 without a BOM. A BOM is skipped on load. |
| `LoadFromStream` | The same document as UTF-8 without a BOM. A BOM is skipped on load. |
| `SaveToFile` | The same document as UTF-8 without a BOM. A BOM is skipped on load. |
| `LoadFromFile` | The same document as UTF-8 without a BOM. A BOM is skipped on load. |
| `ApplyMessage` | Registered edition. Applies one live message and returns False when it is not valid JSON, has another type, an unknown op, misses a required member or updates an unknown id. Never raises. See Live Activity Messages. |
| `ApplyMessageNode` | Registered edition. Applies one live message and returns False when it is not valid JSON, has another type, an unknown op, misses a required member or updates an unknown id. Never raises. See Live Activity Messages. |
| `ApplyLiveMessage` | Registered edition. The IsgcUILiveTarget method, so a live source of sgcUICoreWS delivers activity messages straight to the model, see Live Sources. |

## Method details

### NowUTC

The model clock: the current UTC time, then OnGetNow.

```pascal
function NowUTC: TDateTime;
```

```cpp
System::TDateTime __fastcall NowUTC();
```

### Add

A new item at the model clock, appended as the newest. Returns the item.

```pascal
function Add(const aActorId, aVerb, aObjectName: string): TsgcDashboardActivity;
```

```cpp
TsgcDashboardActivity * __fastcall Add(const UnicodeString aActorId, const UnicodeString aVerb, const UnicodeString aObjectName);
```

### AddActivity

Takes ownership of aItem and inserts it by Time. When its Id is already in the model, the existing item takes the values (dakUpdate) and aItem is freed. Returns the item in the model, or nil when the model is full and aItem is older than every item (aItem is freed).

```pascal
function AddActivity(aItem: TsgcDashboardActivity): TsgcDashboardActivity;
```

```cpp
TsgcDashboardActivity * __fastcall AddActivity(TsgcDashboardActivity * aItem);
```

### IndexOf

Finds an item. The Id lookup is a hash, not a scan.

```pascal
function IndexOf(aItem: TsgcDashboardActivity): Integer;
```

```cpp
int __fastcall IndexOf(TsgcDashboardActivity * aItem);
```

### IndexOfId

Finds an item. The Id lookup is a hash, not a scan.

```pascal
function IndexOfId(const aId: string): Integer;
```

```cpp
int __fastcall IndexOfId(const UnicodeString aId);
```

### FindById

Finds an item. The Id lookup is a hash, not a scan.

```pascal
function FindById(const aId: string): TsgcDashboardActivity;
```

```cpp
TsgcDashboardActivity * __fastcall FindById(const UnicodeString aId);
```

### Delete

Removes items. RemoveById returns False when the Id is unknown.

```pascal
procedure Delete(aIndex: Integer);
```

```cpp
void __fastcall Delete(int aIndex);
```

### RemoveById

Removes items. RemoveById returns False when the Id is unknown.

```pascal
function RemoveById(const aId: string): Boolean;
```

```cpp
bool __fastcall RemoveById(const UnicodeString aId);
```

### Clear

Removes items. RemoveById returns False when the Id is unknown.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### Changed

Sorts the item again when its Time changed and raises dakUpdate.

```pascal
procedure Changed(aItem: TsgcDashboardActivity);
```

```cpp
void __fastcall Changed(TsgcDashboardActivity * aItem);
```

### BeginUpdate

Groups changes. dakRemove is still raised for each item, every other change becomes one dakReset at the last EndUpdate, where the order is settled and MaxItems is applied.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Groups changes. dakRemove is still raised for each item, every other change becomes one dakReset at the last EndUpdate, where the order is settled and MaxItems is applied.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### RegisterView

Used by the views and the tiles: their change handler runs before OnChange.

```pascal
procedure RegisterView(aView: TObject; const aOnChange: TsgcDashboardActivityChangeEvent; const aOnActors: TNotifyEvent = nil);
```

```cpp
void __fastcall RegisterView(TObject * aView, const TsgcDashboardActivityChangeEvent aOnChange, const TNotifyEvent aOnActors = nil);
```

### UnregisterView

Used by the views and the tiles: their change handler runs before OnChange.

```pascal
procedure UnregisterView(aView: TObject);
```

```cpp
void __fastcall UnregisterView(TObject * aView);
```

### FindActor

The presence user of the actor, nil without Presence or when the user is unknown.

```pascal
function FindActor(aItem: TsgcDashboardActivity): TsgcUIPresenceCustomUser;
```

```cpp
TsgcUIPresenceCustomUser * __fastcall FindActor(TsgcDashboardActivity * aItem);
```

### ResolveActorName

What a view shows for the actor: the presence user, else ActorName and ActorInitials, else the "Unknown user" text and initials computed from the name. The colour is the presence user Color when not 0, else a colour of the theme palette picked by a hash of ActorId (of ActorName when ActorId is empty).

```pascal
function ResolveActorName(aItem: TsgcDashboardActivity): string;
```

```cpp
UnicodeString __fastcall ResolveActorName(TsgcDashboardActivity * aItem);
```

### ResolveActorInitials

What a view shows for the actor: the presence user, else ActorName and ActorInitials, else the "Unknown user" text and initials computed from the name. The colour is the presence user Color when not 0, else a colour of the theme palette picked by a hash of ActorId (of ActorName when ActorId is empty).

```pascal
function ResolveActorInitials(aItem: TsgcDashboardActivity): string;
```

```cpp
UnicodeString __fastcall ResolveActorInitials(TsgcDashboardActivity * aItem);
```

### ResolveActorColor

What a view shows for the actor: the presence user, else ActorName and ActorInitials, else the "Unknown user" text and initials computed from the name. The colour is the presence user Color when not 0, else a colour of the theme palette picked by a hash of ActorId (of ActorName when ActorId is empty).

```pascal
function ResolveActorColor(aItem: TsgcDashboardActivity; const aDef: TsgcUIThemeDef): TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall ResolveActorColor(TsgcDashboardActivity * aItem, const TsgcUIThemeDef &aDef);
```

### RequestOlder

Raises OnLoadOlder, unless LoadingOlder is True, HasOlder is False or a request is running. The views call it from the "load older" row.

```pascal
procedure RequestOlder;
```

```cpp
void __fastcall RequestOlder();
```

### BeginLoadOlder

An asynchronous page: BeginLoadOlder shows the loading row, EndLoadOlder sets HasOlder to aHasMore.

```pascal
procedure BeginLoadOlder;
```

```cpp
void __fastcall BeginLoadOlder();
```

### EndLoadOlder

An asynchronous page: BeginLoadOlder shows the loading row, EndLoadOlder sets HasOlder to aHasMore.

```pascal
procedure EndLoadOlder(aHasMore: Boolean);
```

```cpp
void __fastcall EndLoadOlder(bool aHasMore);
```

### SaveToJSON

The JSON document below. LoadFromJSON raises EsgcUIJSONError on malformed JSON or a root that is not an object and then leaves the items unchanged, else it replaces every item (dakReset).

```pascal
function SaveToJSON: string;
```

```cpp
UnicodeString __fastcall SaveToJSON();
```

### LoadFromJSON

The JSON document below. LoadFromJSON raises EsgcUIJSONError on malformed JSON or a root that is not an object and then leaves the items unchanged, else it replaces every item (dakReset).

```pascal
procedure LoadFromJSON(const aJSON: string);
```

```cpp
void __fastcall LoadFromJSON(const UnicodeString aJSON);
```

### SaveToStream

The same document as UTF-8 without a BOM. A BOM is skipped on load.

```pascal
procedure SaveToStream(aStream: TStream);
```

```cpp
void __fastcall SaveToStream(TStream * aStream);
```

### LoadFromStream

The same document as UTF-8 without a BOM. A BOM is skipped on load.

```pascal
procedure LoadFromStream(aStream: TStream);
```

```cpp
void __fastcall LoadFromStream(TStream * aStream);
```

### SaveToFile

The same document as UTF-8 without a BOM. A BOM is skipped on load.

```pascal
procedure SaveToFile(const aFileName: string);
```

```cpp
void __fastcall SaveToFile(const UnicodeString aFileName);
```

### LoadFromFile

The same document as UTF-8 without a BOM. A BOM is skipped on load.

```pascal
procedure LoadFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName);
```

### ApplyMessage

Registered edition. Applies one live message and returns False when it is not valid JSON, has another type, an unknown op, misses a required member or updates an unknown id. Never raises. See Live Activity Messages.

```pascal
function ApplyMessage(const aJSON: string): Boolean;
```

```cpp
bool __fastcall ApplyMessage(const UnicodeString aJSON);
```

### ApplyMessageNode

Registered edition. Applies one live message and returns False when it is not valid JSON, has another type, an unknown op, misses a required member or updates an unknown id. Never raises. See Live Activity Messages.

```pascal
function ApplyMessageNode(aNode: TsgcUIJSONNode): Boolean;
```

```cpp
bool __fastcall ApplyMessageNode(TsgcUIJSONNode * aNode);
```

### ApplyLiveMessage

Registered edition. The IsgcUILiveTarget method, so a live source of sgcUICoreWS delivers activity messages straight to the model, see Live Sources.

```pascal
function ApplyLiveMessage(aNode: TsgcUIJSONNode): Boolean;
```

```cpp
bool __fastcall ApplyLiveMessage(TsgcUIJSONNode * aNode);
```

