# TsgcPlannerData

unit: sgcPlanner_Data

Add `sgcPlanner_Data` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlanner_Data

**TsgcPlannerData** is the shared data of sgcPlanner, a non visual component. It holds the items, the resources, the statuses, the dependencies and the working calendar, and notifies every view bound to it. A Scheduler, a Gantt, a Kanban, a DataSet source, the iCalendar and MS Project components and the renderer can all use the same data object at once.

### Items

A **TsgcPlannerItem** is a task in the Gantt, a card in the Kanban and an event in the Scheduler.

| Property | Type | Description |
| --- | --- | --- |
| Id | string | The unique key of the item. Parents, links, resources of the DataSet source and imported files refer to it. |
| Title, Notes | string | The text of the item. |
| Start, Finish | TDateTime | The dates. Finish is exclusive. StartTime and FinishTime are the exact TsgcPlannerTime values. |
| AllDay | Boolean | An all-day event, shown in the all-day band of the Scheduler. |
| Status | string | The Id of a status: the Kanban column of the card. The match is case sensitive. |
| Progress | Double | Percent complete, 0 to 100. |
| Color | TsgcUIColor | $AARRGGBB. 0 (default) takes the colour of the status, then of the first resource, then a palette colour picked from the Id. |
| ParentId | string | The Id of the parent item. An item with children is a summary item. |
| Tags, Resources | string | Comma separated lists: tags and resource Ids. TagCount, TagAt, ResourceCount and ResourceAt read them. |
| Rank | Integer | The position of the card in its Kanban column. |
| Milestone, Manual | Boolean | A milestone is drawn as a diamond. A manual task keeps its dates when the project is scheduled. |
| Constraint, ConstraintDate | TsgcPlannerConstraint, TDateTime | pcASAP (default) or pcSNET, start no earlier than ConstraintDate. Used by auto-scheduling. |
| BaselineStart, BaselineFinish | TDateTime | The saved plan, 0 when not set. Registered edition to draw them. |
| RecurrenceRule, RecurrenceExceptions | string | An RRULE of RFC 5545, such as `FREQ=WEEKLY;BYDAY=MO,WE`, and a comma list of excluded dates or date times. Expanded in the Registered edition. |
| RecurrenceParentId, RecurrenceDate | string, TDateTime | Set on a modified occurrence: the series it belongs to and the start of the occurrence it replaces. |
| TimeZone | string | The zone of Start and Finish, for example `Europe/Madrid`. Empty (default) is a floating time, shown as it is. DisplayStartTime and DisplayFinishTime give the times in the DisplayTimeZone of the data. See Time Zones. |
| ReminderMinutes | Integer | The minutes before Start a reminder is due. -1 (default) is no reminder. See Reminders. |
| Tag, TagString, TagObject | NativeInt, string, TObject | Free values for your own code, like the properties of the same name of a FireMonkey control, for example the key of the database record behind the item. The planner does not use them, and JSON, iCalendar and Microsoft Project files do not save them. Tag and TagString are published, TagObject is public and the item never frees it. Not to be confused with Tags, the list of labels of the item. |
| IsSummary, Level, Duration, TotalSlack, Critical |  | Public, read only. A summary has children, Level is the depth in the tree, Duration the working minutes on the calendar, TotalSlack and Critical the result of the scheduling engine. |

### Undo and redo

Undo records every add, delete, change and move of an item, a resource, a status or a dependency, so `PlannerData1.Undo.Undo` and `PlannerData1.Undo.Redo` step through the edits made in any view or in code. Wrap several changes in BeginGroup and EndGroup to undo them as one step. See Undo and Redo.

### Example: A working calendar, a recurring meeting and change tracking

```pascal
uses
  SysUtils, Classes,
  sgcPlanner_DateUtils, sgcPlanner_Data;

type
  TPlannerEvents = class
  public
    Modified: Boolean;
    procedure ItemChanging(Sender: TObject; aItem: TsgcPlannerItem;
      const aFields: TsgcPlannerItemFields; var aAccept: Boolean);
    procedure DataChange(Sender: TObject; const aChange: TsgcPlannerChange);
  end;

procedure TPlannerEvents.ItemChanging(Sender: TObject; aItem: TsgcPlannerItem;
  const aFields: TsgcPlannerItemFields; var aAccept: Boolean);
begin
  // a finished task keeps its dates
  if (aItem.Status = 'done') and ((pifStart in aFields) or
    (pifFinish in aFields)) then
    aAccept := False;
end;

procedure TPlannerEvents.DataChange(Sender: TObject;
  const aChange: TsgcPlannerChange);
begin
  // a selection only change is not an edit
  if aChange.Kinds - [pckSelection] <> [] then
    Modified := True;
end;

function CountItemsOfWeek(aData: TsgcPlannerData; aMonday: TDateTime): Integer;
var
  vList: TsgcPlannerOccurrenceArray;
begin
  // half open window [Monday, next Monday), recurring items expanded
  Result := aData.GetOccurrences(sgcPlannerTimeOf(aMonday),
    sgcPlannerTimeOf(aMonday + 7), vList);
end;

procedure SetupData(aData: TsgcPlannerData; aEvents: TPlannerEvents);
var
  oItem: TsgcPlannerItem;
begin
  aData.Calendar.WorkTime := '08:00-12:00,13:00-17:00';
  aData.Calendar.Holidays.AddHoliday(EncodeDate(2026, 12, 25), 'Christmas');
  aData.OnItemChanging := aEvents.ItemChanging;
  aData.OnChange := aEvents.DataChange;

  // a weekly meeting on Mondays and Wednesdays, ten times
  oItem := aData.AddItem('standup');
  oItem.Title := 'Stand-up';
  oItem.Start := EncodeDate(2026, 10, 5) + EncodeTime(9, 0, 0, 0);
  oItem.Finish := EncodeDate(2026, 10, 5) + EncodeTime(9, 15, 0, 0);
  oItem.RecurrenceRule := 'FREQ=WEEKLY;BYDAY=MO,WE;COUNT=10';

  aData.SaveToFile('project.json');
  aEvents.Modified := False;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `SelectedId: string` | `string` | `__property UnicodeString SelectedId;` | Public. The Id of the selected item, shared by the views that have SyncSelection. |
| `Version: Int64 (read-only)` | `Int64` | `__property long long Version /* read-only */;` | Public, read only. Grows on every change except a change of the selection only. |
| `UpdateCount: Integer (read-only)` | `Integer` | `__property int UpdateCount /* read-only */;` | Public, read only. The depth of BeginUpdate. |
| `ProjectStartTime: TsgcPlannerTime` | `TsgcPlannerTime` | `__property TsgcPlannerTime ProjectStartTime;` |  |
| `Items: TsgcPlannerItems` | [TsgcPlannerItems](../types/TsgcPlannerItems.md) | `__property TsgcPlannerItems * Items;` | The tasks, cards and events. See Items below. |
| `Resources: TsgcPlannerResources` | [TsgcPlannerResources](../types/TsgcPlannerResources.md) | `__property TsgcPlannerResources * Resources;` | The people or rooms: Id, Name, Color, Initials (computed from the Name when blank) and Capacity (a Double, default 1 = one full time person, used by the resource histogram). AddResource(aId, aName) and Find(aId). |
| `Statuses: TsgcPlannerStatuses` | [TsgcPlannerStatuses](../types/TsgcPlannerStatuses.md) | `__property TsgcPlannerStatuses * Statuses;` | The workflow states: Id, Caption and Color. They are the default columns of the Kanban. AddStatus(aId, aCaption, aColor = 0) and Find(aId). |
| `Dependencies: TsgcPlannerDependencies` | [TsgcPlannerDependencies](../types/TsgcPlannerDependencies.md) | `__property TsgcPlannerDependencies * Dependencies;` | The links between items: FromId, ToId, Kind (pdkFS default, pdkSS, pdkFF, pdkSF) and Lag in working minutes, negative for a lead. AddDependency(aFromId, aToId, aKind = pdkFS, aLag = 0). |
| `Calendar: TsgcPlannerCalendar` | [TsgcPlannerCalendar](../types/TsgcPlannerCalendar.md) | `__property TsgcPlannerCalendar * Calendar;` | The working calendar: WorkDays (default Monday to Friday, empty means every day), WorkTime (default `08:00-12:00,13:00-17:00`, up to 4 intervals, empty means the whole day), Holidays (Date, Name) and FirstDayOfWeek (default pwdMonday). Methods IsWorkingDay, IsWorkingTime, WorkingMinutesPerDay, NextWorkingTime, PrevWorkingTime, AddWorkingMinutes and WorkingMinutesBetween. |
| `ProjectStart: TDateTime` | `TDateTime` | `__property System::TDateTime ProjectStart;` | The start of the project for auto-scheduling. 0 uses the earliest Start of the tasks. ProjectStartTime is its TsgcPlannerTime twin. |
| `DisplayTimeZone: string` | `string` | `__property UnicodeString DisplayTimeZone;` | The time zone the items are shown in. Empty (default) is the local zone of the system. Only items with a TimeZone are converted, through their DisplayStartTime and DisplayFinishTime. See Time Zones. |
| `Undo: TsgcPlannerUndoManager` | [TsgcPlannerUndoManager](../types/TsgcPlannerUndoManager.md) | `__property TsgcPlannerUndoManager * Undo;` | Undo and redo of the changes to the items, resources, statuses and dependencies: Undo, Redo, CanUndo, CanRedo, UndoCaption, RedoCaption, BeginGroup and EndGroup (several changes as one step), Clear, Enabled (default True), Limit (default 100 steps) and OnChange. See Undo and Redo. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnChange: TsgcPlannerChangeEvent` | [TsgcPlannerChangeEvent](../types/TsgcPlannerChangeEvent.md) | `__property TsgcPlannerChangeEvent OnChange;` | After the outermost EndUpdate of a change, after the listeners: aChange with Kinds, ItemId (when exactly one item changed) and Version. The handler may change the data again. |
| `OnItemChanging: TsgcPlannerItemChangingEvent` | [TsgcPlannerItemChangingEvent](../types/TsgcPlannerItemChangingEvent.md) | `__property TsgcPlannerItemChangingEvent OnItemChanging;` | Before a view commits an edit made with the mouse: aItem, aFields (a set of pifStart, pifFinish, pifStatus, pifProgress and the other item fields) and var aAccept. Set aAccept to False to cancel the drop. |

## Methods

Delphi

```pascal
procedure BeginUpdate;
procedure EndUpdate;
procedure AddListener(aListener: TsgcPlannerChangeEvent);
procedure RemoveListener(aListener: TsgcPlannerChangeEvent);
function ItemChanging(Sender: TObject; aItem: TsgcPlannerItem; const aFields: TsgcPlannerItemFields): Boolean;
function AddItem(const aId: string = ''): TsgcPlannerItem;
function FindItem(const aId: string): TsgcPlannerItem;
function IndexOfItem(const aId: string): Integer;
function DeleteItem(const aId: string): Boolean;
function MoveItem(const aId, aStatus: string; aRank: Integer): Boolean;
function ChildrenOf(const aId: string; var aList: TsgcPlannerItemArray): Integer;
procedure UpdateSummaries;
function GetOccurrences(const aStart, aFinish: TsgcPlannerTime; var aList: TsgcPlannerOccurrenceArray): Integer;
function GetRange(out aStart, aFinish: TsgcPlannerTime): Boolean;
procedure Clear;
procedure LoadFromJSON(const aText: string);
function SaveToJSON: string;
procedure LoadFromFile(const aFileName: string);
procedure SaveToFile(const aFileName: string);
```

C++Builder

```cpp
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall AddListener(TsgcPlannerChangeEvent aListener);
void __fastcall RemoveListener(TsgcPlannerChangeEvent aListener);
bool __fastcall ItemChanging(TObject * Sender, TsgcPlannerItem * aItem, const TsgcPlannerItemFields aFields);
TsgcPlannerItem * __fastcall AddItem(const UnicodeString aId = '');
TsgcPlannerItem * __fastcall FindItem(const UnicodeString aId);
int __fastcall IndexOfItem(const UnicodeString aId);
bool __fastcall DeleteItem(const UnicodeString aId);
bool __fastcall MoveItem(const UnicodeString aId, const UnicodeString aStatus, int aRank);
int __fastcall ChildrenOf(const UnicodeString aId, TsgcPlannerItemArray &aList);
void __fastcall UpdateSummaries();
int __fastcall GetOccurrences(const TsgcPlannerTime aStart, const TsgcPlannerTime aFinish, TsgcPlannerOccurrenceArray &aList);
bool __fastcall GetRange(TsgcPlannerTime &aStart, TsgcPlannerTime &aFinish);
void __fastcall Clear();
void __fastcall LoadFromJSON(const UnicodeString aText);
UnicodeString __fastcall SaveToJSON();
void __fastcall LoadFromFile(const UnicodeString aFileName);
void __fastcall SaveToFile(const UnicodeString aFileName);
```

| Methods | Description |
| --- | --- |
| `BeginUpdate` | Group changes. The listeners and OnChange are raised once after the outermost EndUpdate. |
| `EndUpdate` | Group changes. The listeners and OnChange are raised once after the outermost EndUpdate. |
| `AddListener` | Register a TsgcPlannerChangeEvent that is told about every change. The views use it. A listener must not change the data. |
| `RemoveListener` | Register a TsgcPlannerChangeEvent that is told about every change. The views use it. A listener must not change the data. |
| `ItemChanging` | Raises OnItemChanging and returns aAccept. A custom view calls it before it commits an edit. |
| `AddItem` | Adds an item with that Id. |
| `FindItem` | Finds an item by Id through a sorted index. nil or -1 when there is none. |
| `IndexOfItem` | Finds an item by Id through a sorted index. nil or -1 when there is none. |
| `DeleteItem` | Deletes an item, its modified occurrences and its links. Its children move to its parent and the selection is cleared when it was selected. False for an unknown Id. |
| `MoveItem` | Moves a card to a status and a position, and renumbers the ranks of both columns. This is what a Kanban drop does. |
| `ChildrenOf` | The children of an item, or the root items for an empty Id. |
| `UpdateSummaries` | Rolls the dates of the leaves up into their summaries, with the progress weighted by the working duration of the leaves. |
| `GetOccurrences` | The occurrences in the half open window [aStart, aFinish) as TsgcPlannerTime, sorted by start. In the Registered edition a recurring item gives one occurrence per date of its rule, less its exceptions and its modified occurrences. |
| `GetRange` | The earliest start and the latest finish of the items. False when there are none. |
| `Clear` | Deletes the items, resources, statuses and dependencies. The calendar and ProjectStart are kept. |
| `LoadFromJSON` | The whole data as JSON (UTF-8 without BOM). A document that cannot be read raises EsgcPlannerError and leaves the data unchanged. |
| `SaveToJSON` | The whole data as JSON (UTF-8 without BOM). A document that cannot be read raises EsgcPlannerError and leaves the data unchanged. |
| `LoadFromFile` | The whole data as JSON (UTF-8 without BOM). A document that cannot be read raises EsgcPlannerError and leaves the data unchanged. |
| `SaveToFile` | The whole data as JSON (UTF-8 without BOM). A document that cannot be read raises EsgcPlannerError and leaves the data unchanged. |

## Method details

### BeginUpdate

Group changes. The listeners and OnChange are raised once after the outermost EndUpdate.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Group changes. The listeners and OnChange are raised once after the outermost EndUpdate.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### AddListener

Register a TsgcPlannerChangeEvent that is told about every change. The views use it. A listener must not change the data.

```pascal
procedure AddListener(aListener: TsgcPlannerChangeEvent);
```

```cpp
void __fastcall AddListener(TsgcPlannerChangeEvent aListener);
```

### RemoveListener

Register a TsgcPlannerChangeEvent that is told about every change. The views use it. A listener must not change the data.

```pascal
procedure RemoveListener(aListener: TsgcPlannerChangeEvent);
```

```cpp
void __fastcall RemoveListener(TsgcPlannerChangeEvent aListener);
```

### ItemChanging

Raises OnItemChanging and returns aAccept. A custom view calls it before it commits an edit.

```pascal
function ItemChanging(Sender: TObject; aItem: TsgcPlannerItem; const aFields: TsgcPlannerItemFields): Boolean;
```

```cpp
bool __fastcall ItemChanging(TObject * Sender, TsgcPlannerItem * aItem, const TsgcPlannerItemFields aFields);
```

**Returns:** Boolean

### AddItem

Adds an item with that Id.

```pascal
function AddItem(const aId: string = ''): TsgcPlannerItem;
```

```cpp
TsgcPlannerItem * __fastcall AddItem(const UnicodeString aId = '');
```

**Returns:** TsgcPlannerItem

### FindItem

Finds an item by Id through a sorted index. nil or -1 when there is none.

```pascal
function FindItem(const aId: string): TsgcPlannerItem;
```

```cpp
TsgcPlannerItem * __fastcall FindItem(const UnicodeString aId);
```

**Returns:** TsgcPlannerItem, Integer

### IndexOfItem

Finds an item by Id through a sorted index. nil or -1 when there is none.

```pascal
function IndexOfItem(const aId: string): Integer;
```

```cpp
int __fastcall IndexOfItem(const UnicodeString aId);
```

**Returns:** TsgcPlannerItem, Integer

### DeleteItem

Deletes an item, its modified occurrences and its links. Its children move to its parent and the selection is cleared when it was selected. False for an unknown Id.

```pascal
function DeleteItem(const aId: string): Boolean;
```

```cpp
bool __fastcall DeleteItem(const UnicodeString aId);
```

**Returns:** Boolean

### MoveItem

Moves a card to a status and a position, and renumbers the ranks of both columns. This is what a Kanban drop does.

```pascal
function MoveItem(const aId, aStatus: string; aRank: Integer): Boolean;
```

```cpp
bool __fastcall MoveItem(const UnicodeString aId, const UnicodeString aStatus, int aRank);
```

**Returns:** Boolean

### ChildrenOf

The children of an item, or the root items for an empty Id.

```pascal
function ChildrenOf(const aId: string; var aList: TsgcPlannerItemArray): Integer;
```

```cpp
int __fastcall ChildrenOf(const UnicodeString aId, TsgcPlannerItemArray &aList);
```

**Returns:** Integer

### UpdateSummaries

Rolls the dates of the leaves up into their summaries, with the progress weighted by the working duration of the leaves.

```pascal
procedure UpdateSummaries;
```

```cpp
void __fastcall UpdateSummaries();
```

### GetOccurrences

The occurrences in the half open window [aStart, aFinish) as TsgcPlannerTime, sorted by start. In the Registered edition a recurring item gives one occurrence per date of its rule, less its exceptions and its modified occurrences.

```pascal
function GetOccurrences(const aStart, aFinish: TsgcPlannerTime; var aList: TsgcPlannerOccurrenceArray): Integer;
```

```cpp
int __fastcall GetOccurrences(const TsgcPlannerTime aStart, const TsgcPlannerTime aFinish, TsgcPlannerOccurrenceArray &aList);
```

**Returns:** Integer

### GetRange

The earliest start and the latest finish of the items. False when there are none.

```pascal
function GetRange(out aStart, aFinish: TsgcPlannerTime): Boolean;
```

```cpp
bool __fastcall GetRange(TsgcPlannerTime &aStart, TsgcPlannerTime &aFinish);
```

**Returns:** Boolean

### Clear

Deletes the items, resources, statuses and dependencies. The calendar and ProjectStart are kept.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### LoadFromJSON

The whole data as JSON (UTF-8 without BOM). A document that cannot be read raises EsgcPlannerError and leaves the data unchanged.

```pascal
procedure LoadFromJSON(const aText: string);
```

```cpp
void __fastcall LoadFromJSON(const UnicodeString aText);
```

### SaveToJSON

The whole data as JSON (UTF-8 without BOM). A document that cannot be read raises EsgcPlannerError and leaves the data unchanged.

```pascal
function SaveToJSON: string;
```

```cpp
UnicodeString __fastcall SaveToJSON();
```

### LoadFromFile

The whole data as JSON (UTF-8 without BOM). A document that cannot be read raises EsgcPlannerError and leaves the data unchanged.

```pascal
procedure LoadFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName);
```

### SaveToFile

The whole data as JSON (UTF-8 without BOM). A document that cannot be read raises EsgcPlannerError and leaves the data unchanged.

```pascal
procedure SaveToFile(const aFileName: string);
```

```cpp
void __fastcall SaveToFile(const UnicodeString aFileName);
```

