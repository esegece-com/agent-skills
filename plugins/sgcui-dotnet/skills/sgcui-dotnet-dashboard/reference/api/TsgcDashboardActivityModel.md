# TsgcDashboardActivityModel

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard
host: none (model, shared by every host)
delphi: TsgcDashboardActivityModel (unit sgcDashboard_Activity)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

### Routines

| Routine | Description |
| --- | --- |
| sgcDashboardActivityAgeSeconds(aTimeUTC, aNowUTC) | Whole seconds from aTimeUTC to aNowUTC. A negative age is 0. |
| sgcDashboardActivityRelativeText(aSeconds, aLocale) | "just now" under 60 seconds, then minutes under an hour, hours under a day, then days, in the active sgcUI language and plural aware. aLocale picks the plural rule, empty is the active language. |
| sgcDashboardActivityPluralForm(aLocale, aCount) | 0 one, 1 few, 2 other. en, de, es, it, nl and br: one when n is 1. fr: one when n is 0 or 1. pl: one when n is 1, few when n mod 10 is 2 to 4 and n mod 100 is not 12 to 14, else other. ja, ko, zh and tr: always other. |
| sgcDashboardActivityPluralText(aOne, aFew, aOther, aCount, aLocale) | The resource string of the plural form, formatted with aCount. |
| sgcDashboardActivityOutcomeKind(aOutcome) | daoSuccess, daoFailure, daoNone (empty) or daoNeutral, without case and trimmed. |

### .NET

The .NET model is **TsgcDashboardActivityModel** in the esegece.sgcDashboard namespace, with the same members, the same JSON file and the same relative time and plural rules. Events are delegate properties. ApplyMessage is compiled only when SGC_COMMUNITY is not defined. See .NET Classes.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int Count { get; }` | `int` | Public. The items, index 0 the oldest. |
| `bool HasOlder { get; set; }` | `bool` | Public. True shows the "load older" row at the end of the views. |
| `TsgcDashboardActivity this[int aIndex] { get; }` | [TsgcDashboardActivity](../types/TsgcDashboardActivity.md) | |
| `bool LoadingOlder { get; }` | `bool` | Public, read only. True between BeginLoadOlder and EndLoadOlder. |
| `int MaxItems { get; set; }` | `int` | The most items kept, 10000 by default. The oldest items are dropped. 0 or less is unlimited. |
| `TsgcDashboardActivityChangeEvent OnChange { get; set; }` | [TsgcDashboardActivityChangeEvent](../types/TsgcDashboardActivityChangeEvent.md) | TsgcDashboardActivityChangeEvent. aKind is dakAdd, dakUpdate, dakRemove or dakReset. aItem is nil for dakReset; for dakRemove it is valid during the call and freed after it. Paging state (HasOlder, LoadingOlder) and verb changes raise dakReset. |
| `TsgcDashboardActivityGetNowEvent OnGetNow { get; set; }` | [TsgcDashboardActivityGetNowEvent](../types/TsgcDashboardActivityGetNowEvent.md) | TsgcDashboardActivityGetNowEvent. Replaces the clock, for tests. |
| `TsgcDashboardActivityLoadOlderEvent OnLoadOlder { get; set; }` | [TsgcDashboardActivityLoadOlderEvent](../types/TsgcDashboardActivityLoadOlderEvent.md) | TsgcDashboardActivityLoadOlderEvent. Asks for the items older than the oldest one. aHasMore enters as True: a synchronous handler adds the items and sets it, an asynchronous one calls BeginLoadOlder now and EndLoadOlder when the page arrives. |
| `TsgcUIPresenceModel Presence { get; set; }` | [TsgcUIPresenceModel](../types/TsgcUIPresenceModel.md) | The users of the actors: name, initials, avatar colour and presence dot. nil shows the fallback names and initials only. A change of a presence user repaints the views without rebuilding them. |
| `int UpdateCount { get; }` | `int` | Public, read only. The BeginUpdate depth. |
| `TsgcDashboardActivityVerbs Verbs { get; }` | [TsgcDashboardActivityVerbs](../types/TsgcDashboardActivityVerbs.md) | The verbs, see above. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcDashboardActivity Add(string aActorId, string aVerb, string aObjectName)` | [TsgcDashboardActivity](../types/TsgcDashboardActivity.md) | A new item at the model clock, appended as the newest. Returns the item. |
| `TsgcDashboardActivity AddActivity(TsgcDashboardActivity aItem)` | [TsgcDashboardActivity](../types/TsgcDashboardActivity.md) | Takes ownership of aItem and inserts it by Time. When its Id is already in the model, the existing item takes the values (dakUpdate) and aItem is freed. Returns the item in the model, or nil when the model is full and aItem is older than every item (aItem is freed). |
| `bool ApplyLiveMessage(TsgcUIJSONNode aNode)` | `bool` | Registered edition. The IsgcUILiveTarget method, so a live source of sgcUICoreWS delivers activity messages straight to the model, see Live Sources. |
| `bool ApplyMessage(string aJSON)` | `bool` | Registered edition. Applies one live message and returns False when it is not valid JSON, has another type, an unknown op, misses a required member or updates an unknown id. Never raises. See Live Activity Messages. |
| `bool ApplyMessageNode(TsgcUIJSONNode aNode)` | `bool` | Registered edition. Applies one live message and returns False when it is not valid JSON, has another type, an unknown op, misses a required member or updates an unknown id. Never raises. See Live Activity Messages. |
| `void BeginLoadOlder()` | `void` | An asynchronous page: BeginLoadOlder shows the loading row, EndLoadOlder sets HasOlder to aHasMore. |
| `void BeginUpdate()` | `void` | Groups changes. dakRemove is still raised for each item, every other change becomes one dakReset at the last EndUpdate, where the order is settled and MaxItems is applied. |
| `void Changed(TsgcDashboardActivity aItem)` | `void` | Sorts the item again when its Time changed and raises dakUpdate. |
| `void Clear()` | `void` | Removes items. RemoveById returns False when the Id is unknown. |
| `void Delete(int aIndex)` | `void` | Removes items. RemoveById returns False when the Id is unknown. |
| `void EndLoadOlder(bool aHasMore)` | `void` | An asynchronous page: BeginLoadOlder shows the loading row, EndLoadOlder sets HasOlder to aHasMore. |
| `void EndUpdate()` | `void` | Groups changes. dakRemove is still raised for each item, every other change becomes one dakReset at the last EndUpdate, where the order is settled and MaxItems is applied. |
| `TsgcUIPresenceCustomUser FindActor(TsgcDashboardActivity aItem)` | [TsgcUIPresenceCustomUser](../types/TsgcUIPresenceCustomUser.md) | The presence user of the actor, nil without Presence or when the user is unknown. |
| `TsgcDashboardActivity FindById(string aId)` | [TsgcDashboardActivity](../types/TsgcDashboardActivity.md) | Finds an item. The Id lookup is a hash, not a scan. |
| `int IndexOf(TsgcDashboardActivity aItem)` | `int` | Finds an item. The Id lookup is a hash, not a scan. |
| `int IndexOfId(string aId)` | `int` | Finds an item. The Id lookup is a hash, not a scan. |
| `void LoadFromFile(string aFileName)` | `void` | The same document as UTF-8 without a BOM. A BOM is skipped on load. |
| `void LoadFromJSON(string aJSON)` | `void` | The JSON document below. LoadFromJSON raises EsgcUIJSONError on malformed JSON or a root that is not an object and then leaves the items unchanged, else it replaces every item (dakReset). |
| `void LoadFromStream(Stream aStream)` | `void` | The same document as UTF-8 without a BOM. A BOM is skipped on load. |
| `DateTime NowUTC()` | `DateTime` | The model clock: the current UTC time, then OnGetNow. |
| `void RegisterView(object aView, TsgcDashboardActivityChangeEvent aOnChange, TsgcUINotifyEvent aOnActors)` | `void` | Used by the views and the tiles: their change handler runs before OnChange. |
| `bool RemoveById(string aId)` | `bool` | Removes items. RemoveById returns False when the Id is unknown. |
| `void RequestOlder()` | `void` | Raises OnLoadOlder, unless LoadingOlder is True, HasOlder is False or a request is running. The views call it from the "load older" row. |
| `uint ResolveActorColor(TsgcDashboardActivity aItem, TsgcUIThemeDef aDef)` | `uint` | What a view shows for the actor: the presence user, else ActorName and ActorInitials, else the "Unknown user" text and initials computed from the name. The colour is the presence user Color when not 0, else a colour of the theme palette picked by a hash of ActorId (of ActorName when ActorId is empty). |
| `string ResolveActorInitials(TsgcDashboardActivity aItem)` | `string` | What a view shows for the actor: the presence user, else ActorName and ActorInitials, else the "Unknown user" text and initials computed from the name. The colour is the presence user Color when not 0, else a colour of the theme palette picked by a hash of ActorId (of ActorName when ActorId is empty). |
| `string ResolveActorName(TsgcDashboardActivity aItem)` | `string` | What a view shows for the actor: the presence user, else ActorName and ActorInitials, else the "Unknown user" text and initials computed from the name. The colour is the presence user Color when not 0, else a colour of the theme palette picked by a hash of ActorId (of ActorName when ActorId is empty). |
| `void SaveToFile(string aFileName)` | `void` | The same document as UTF-8 without a BOM. A BOM is skipped on load. |
| `string SaveToJSON()` | `string` | The JSON document below. LoadFromJSON raises EsgcUIJSONError on malformed JSON or a root that is not an object and then leaves the items unchanged, else it replaces every item (dakReset). |
| `void SaveToStream(Stream aStream)` | `void` | The same document as UTF-8 without a BOM. A BOM is skipped on load. |
| `void UnregisterView(object aView)` | `void` | Used by the views and the tiles: their change handler runs before OnChange. |

