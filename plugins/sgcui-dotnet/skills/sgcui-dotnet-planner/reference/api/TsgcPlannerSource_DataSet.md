# TsgcPlannerSource_DataSet

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner
host: none (model, shared by every host)
delphi: TsgcPlannerSource_DataSet (unit sgcPlanner_Source_DataSet)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlanner_Source_DataSet

**TsgcPlannerSource_DataSet** binds a TsgcPlannerData to TDataSets: DataSet holds the items, ResourceDataSet the resources and DependencyDataSet the dependencies. It needs only the DB unit, so it works with any dataset, in VCL, FireMonkey or a service. It is part of every edition.

### Loading

- Active True loads every open DataSet, and opening a DataSet while Active loads it. A load replaces the items, the resources and the dependencies in one update, so every bound view gets one notification. The current record of each DataSet is restored afterwards.
- Dates come from date and time fields, from numeric fields or from ISO 8601 text. Booleans come from boolean or numeric fields or from text (1, T, True, Y, Yes). Colours come from numeric fields (ARGB) or from text (#RRGGBB, #AARRGGBB, $AARRGGBB). A null gives the default value, and a null Finish gives Finish = Start, or the next midnight for an all-day item.
- Without a DependencyDataSet, DependsOnField holds the comma separated Ids of the predecessors of the item, read as finish to start links.

### Live updates and write-back

- With LiveUpdates, a posted edit or insert updates or adds that one item, and a change of the record count (a delete, a filter, a refresh) synchronises the items by Id. Scrolling and unposted edits change nothing.
- Throttle coalesces live updates: the first change is applied at once, and the changes that follow within Throttle milliseconds become one resynchronisation by Id when the window closes. The resync is queued to the main thread with TThread.Queue, so a console application must call CheckSynchronize.
- FollowCursor selects the item of the current record (Data.SelectedId) when DataSet scrolls. Nothing is loaded or written.
- Loads from the DataSets do not record undo steps, so Data.Undo holds only the edits made in the planner.
- With WriteBack, an edit in a view or in code is written to the DataSet: the record is found with Locate on the Id field, the changed mapped fields are assigned and the record is posted at once. A new item appends a record and a deleted item deletes its record. Resources are never written, nor calculated, lookup and read only fields. Nothing is written while the DataSet is in edit or insert state; the pending changes are written when it is back in browse state.
- OnBeforeWriteBack fires before an item record is inserted, updated or deleted, and aAllow False skips the write. OnWriteBack fires after the record was posted or deleted. A refused write reverts the items to the DataSet: the change is undone in the data, and a refused delete adds the item again.
- A Post or Delete that fails cancels the record, reverts the items to the DataSet and fires OnWriteBackError. aHandled is True by default and swallows the exception. Without a handler, or with aHandled False, the exception is raised again after the revert.
- Undo and redo of Data.Undo are ordinary changes of the data, so they are written back to the DataSet.
- The links of DependencyDataSet are written back as before, with no events.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Loads the open DataSets and follows them. Default False. |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` | The data to fill. |
| `DataTable DataSet { get; set; }` | `DataTable` | The items, one record per item. |
| `DataTable DependencyDataSet { get; set; }` | `DataTable` | The links: FromField, ToField, KindField (FS, SS, FF, SF or the ordinal) and LagField (working minutes), defaults FromId, ToId, Kind and Lag. |
| `TsgcPlannerSourceDependencyFields DependencyFields { get; set; }` | [TsgcPlannerSourceDependencyFields](../types/TsgcPlannerSourceDependencyFields.md) | The links: FromField, ToField, KindField (FS, SS, FF, SF or the ordinal) and LagField (working minutes), defaults FromId, ToId, Kind and Lag. |
| `TsgcPlannerSourceItemFields ItemFields { get; set; }` | [TsgcPlannerSourceItemFields](../types/TsgcPlannerSourceItemFields.md) | The field of each item value: IdField, TitleField, StartField, FinishField, AllDayField, StatusField, ProgressField, ColorField, ParentField, TagsField, ResourcesField, RankField, NotesField, RecurrenceField, DependsOnField, ImageIndexField, FooterField, BorderColorField and BorderWidthField. The defaults are Id, Title, Start, Finish, AllDay, Status, Progress, Color, ParentId, Tags, Resources, Rank, Notes, RecurrenceRule, DependsOn, ImageIndex, Footer, BorderColor and BorderWidth. The last four feed the tile of the Scheduler. See Tile appearance. A name that is empty or not found in the DataSet is ignored. |
| `bool LiveUpdates { get; set; }` | `bool` | Follows the posts, inserts, deletes and refreshes of the DataSets. Default True. |
| `TsgcPlannerSourceLoadItemEvent OnLoadItem { get; set; }` | [TsgcPlannerSourceLoadItemEvent](../types/TsgcPlannerSourceLoadItemEvent.md) | After the mapped fields of a record were copied to its item: aDataSet, on that record, and aItem, so the application can fill other item properties. |
| `DataTable ResourceDataSet { get; set; }` | `DataTable` | The resources: IdField, NameField, ColorField, InitialsField and CapacityField, defaults Id, Name, Color, Initials and Capacity. CapacityField fills the Capacity of the resource, and a null gives 1. Read only. |
| `TsgcPlannerSourceResourceFields ResourceFields { get; set; }` | [TsgcPlannerSourceResourceFields](../types/TsgcPlannerSourceResourceFields.md) | The resources: IdField, NameField, ColorField, InitialsField and CapacityField, defaults Id, Name, Color, Initials and Capacity. CapacityField fills the Capacity of the resource, and a null gives 1. Read only. |
| `bool WriteBack { get; set; }` | `bool` | Writes the changes of the data to DataSet and DependencyDataSet. Default True. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `void Load()` | `void` | Loads every open DataSet now, Active or not. Nothing happens when Data is nil. |
| `void Refresh()` | `void` | Loads again when Active. |

