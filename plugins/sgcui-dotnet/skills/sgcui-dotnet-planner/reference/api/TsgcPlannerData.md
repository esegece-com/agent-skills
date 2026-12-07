# TsgcPlannerData

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner
host: none (model, shared by every host)
delphi: TsgcPlannerData (unit sgcPlanner_Data)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcPlannerCalendar Calendar { get; set; }` | [TsgcPlannerCalendar](../types/TsgcPlannerCalendar.md) | The working calendar: WorkDays (default Monday to Friday, empty means every day), WorkTime (default `08:00-12:00,13:00-17:00`, up to 4 intervals, empty means the whole day), Holidays (Date, Name) and FirstDayOfWeek (default pwdMonday). Methods IsWorkingDay, IsWorkingTime, WorkingMinutesPerDay, NextWorkingTime, PrevWorkingTime, AddWorkingMinutes and WorkingMinutesBetween. |
| `TsgcPlannerDependencies Dependencies { get; set; }` | [TsgcPlannerDependencies](../types/TsgcPlannerDependencies.md) | The links between items: FromId, ToId, Kind (pdkFS default, pdkSS, pdkFF, pdkSF) and Lag in working minutes, negative for a lead. AddDependency(aFromId, aToId, aKind = pdkFS, aLag = 0). |
| `string DisplayTimeZone { get; set; }` | `string` | The time zone the items are shown in. Empty (default) is the local zone of the system. Only items with a TimeZone are converted, through their DisplayStartTime and DisplayFinishTime. See Time Zones. |
| `TsgcPlannerItems Items { get; set; }` | [TsgcPlannerItems](../types/TsgcPlannerItems.md) | The tasks, cards and events. See Items below. |
| `TsgcPlannerChangeEvent OnChange { get; set; }` | [TsgcPlannerChangeEvent](../types/TsgcPlannerChangeEvent.md) | After the outermost EndUpdate of a change, after the listeners: aChange with Kinds, ItemId (when exactly one item changed) and Version. The handler may change the data again. |
| `TsgcPlannerItemChangingEvent OnItemChanging { get; set; }` | [TsgcPlannerItemChangingEvent](../types/TsgcPlannerItemChangingEvent.md) | Before a view commits an edit made with the mouse: aItem, aFields (a set of pifStart, pifFinish, pifStatus, pifProgress and the other item fields) and var aAccept. Set aAccept to False to cancel the drop. |
| `DateTime ProjectStart { get; set; }` | `DateTime` | The start of the project for auto-scheduling. 0 uses the earliest Start of the tasks. ProjectStartTime is its TsgcPlannerTime twin. |
| `long ProjectStartTime { get; set; }` | `long` | |
| `TsgcPlannerResources Resources { get; set; }` | [TsgcPlannerResources](../types/TsgcPlannerResources.md) | The people or rooms: Id, Name, Color, Initials (computed from the Name when blank) and Capacity (a Double, default 1 = one full time person, used by the resource histogram). AddResource(aId, aName) and Find(aId). |
| `string SelectedId { get; set; }` | `string` | Public. The Id of the selected item, shared by the views that have SyncSelection. |
| `TsgcPlannerStatuses Statuses { get; set; }` | [TsgcPlannerStatuses](../types/TsgcPlannerStatuses.md) | The workflow states: Id, Caption and Color. They are the default columns of the Kanban. AddStatus(aId, aCaption, aColor = 0) and Find(aId). |
| `TsgcPlannerUndoManager Undo { get; set; }` | [TsgcPlannerUndoManager](../types/TsgcPlannerUndoManager.md) | Undo and redo of the changes to the items, resources, statuses and dependencies: Undo, Redo, CanUndo, CanRedo, UndoCaption, RedoCaption, BeginGroup and EndGroup (several changes as one step), Clear, Enabled (default True), Limit (default 100 steps) and OnChange. See Undo and Redo. |
| `int UpdateCount { get; }` | `int` | Public, read only. The depth of BeginUpdate. |
| `long Version { get; }` | `long` | Public, read only. Grows on every change except a change of the selection only. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcPlannerItem AddItem(string aId)` | [TsgcPlannerItem](../types/TsgcPlannerItem.md) | Adds an item with that Id. |
| `void AddListener(TsgcPlannerChangeEvent aListener)` | `void` | Register a TsgcPlannerChangeEvent that is told about every change. The views use it. A listener must not change the data. |
| `void BeginUpdate()` | `void` | Group changes. The listeners and OnChange are raised once after the outermost EndUpdate. |
| `int ChildrenOf(string aId, ref TsgcPlannerItem[] aList)` | `int` | The children of an item, or the root items for an empty Id. |
| `void Clear()` | `void` | Deletes the items, resources, statuses and dependencies. The calendar and ProjectStart are kept. |
| `bool DeleteItem(string aId)` | `bool` | Deletes an item, its modified occurrences and its links. Its children move to its parent and the selection is cleared when it was selected. False for an unknown Id. |
| `void EndUpdate()` | `void` | Group changes. The listeners and OnChange are raised once after the outermost EndUpdate. |
| `TsgcPlannerItem FindItem(string aId)` | [TsgcPlannerItem](../types/TsgcPlannerItem.md) | Finds an item by Id through a sorted index. nil or -1 when there is none. |
| `int GetOccurrences(long aStart, long aFinish, ref TsgcPlannerOccurrence[] aList)` | `int` | The occurrences in the half open window [aStart, aFinish) as TsgcPlannerTime, sorted by start. In the Registered edition a recurring item gives one occurrence per date of its rule, less its exceptions and its modified occurrences. |
| `bool GetRange(out long aStart, out long aFinish)` | `bool` | The earliest start and the latest finish of the items. False when there are none. |
| `int IndexOfItem(string aId)` | `int` | Finds an item by Id through a sorted index. nil or -1 when there is none. |
| `bool ItemChanging(object Sender, TsgcPlannerItem aItem, TsgcPlannerItemFields aFields)` | `bool` | Raises OnItemChanging and returns aAccept. A custom view calls it before it commits an edit. |
| `void LoadFromFile(string aFileName)` | `void` | The whole data as JSON (UTF-8 without BOM). A document that cannot be read raises EsgcPlannerError and leaves the data unchanged. |
| `void LoadFromJSON(string aText)` | `void` | The whole data as JSON (UTF-8 without BOM). A document that cannot be read raises EsgcPlannerError and leaves the data unchanged. |
| `bool MoveItem(string aId, string aStatus, int aRank)` | `bool` | Moves a card to a status and a position, and renumbers the ranks of both columns. This is what a Kanban drop does. |
| `void RemoveListener(TsgcPlannerChangeEvent aListener)` | `void` | Register a TsgcPlannerChangeEvent that is told about every change. The views use it. A listener must not change the data. |
| `void SaveToFile(string aFileName)` | `void` | The whole data as JSON (UTF-8 without BOM). A document that cannot be read raises EsgcPlannerError and leaves the data unchanged. |
| `string SaveToJSON()` | `string` | The whole data as JSON (UTF-8 without BOM). A document that cannot be read raises EsgcPlannerError and leaves the data unchanged. |
| `void UpdateSummaries()` | `void` | Rolls the dates of the leaves up into their summaries, with the progress weighted by the working duration of the leaves. |

