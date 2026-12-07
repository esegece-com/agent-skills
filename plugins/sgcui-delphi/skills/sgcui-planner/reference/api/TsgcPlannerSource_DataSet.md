# TsgcPlannerSource_DataSet

unit: sgcPlanner_Source_DataSet

Add `sgcPlanner_Source_DataSet` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

### Example: Tasks and people from two tables

```pascal
uses
  SysUtils, Classes, DB,
  sgcPlanner_Data, sgcPlanner_Source_DataSet;

type
  TSourceEvents = class
  public
    procedure LoadItem(Sender: TObject; aDataSet: TDataSet;
      aItem: TsgcPlannerItem);
  end;

procedure TSourceEvents.LoadItem(Sender: TObject; aDataSet: TDataSet;
  aItem: TsgcPlannerItem);
begin
  // a column the field maps do not cover
  if aDataSet.FieldByName('Priority').AsInteger > 2 then
    aItem.Tags := 'urgent';
end;

function BindTasks(aOwner: TComponent; aData: TsgcPlannerData;
  aTasks, aPeople: TDataSet; aEvents: TSourceEvents)
  : TsgcPlannerSource_DataSet;
begin
  Result := TsgcPlannerSource_DataSet.Create(aOwner);
  Result.Data := aData;
  // the task table uses its own column names
  Result.DataSet := aTasks;
  Result.ItemFields.IdField := 'TaskId';
  Result.ItemFields.TitleField := 'Name';
  Result.ItemFields.StartField := 'StartDate';
  Result.ItemFields.FinishField := 'DueDate';
  Result.ItemFields.ResourcesField := 'Owner';
  // the people table matches the default names except one
  Result.ResourceDataSet := aPeople;
  Result.ResourceFields.NameField := 'FullName';
  Result.OnLoadItem := aEvents.LoadItem;
  Result.WriteBack := True;
  Result.Active := True;
end;
```

### Example: write-back events

```pascal
uses
  SysUtils, Classes, DB,
  sgcPlanner_Data, sgcPlanner_Source_DataSet;

type
  TWriteRules = class
  private
    FLog: TStrings;
  public
    constructor Create(aLog: TStrings);
    procedure BeforeWriteBack(Sender: TObject; const aId: string;
      aKind: TsgcPlannerSourceWriteKind; var aAllow: Boolean);
    procedure WriteBackDone(Sender: TObject; const aId: string;
      aKind: TsgcPlannerSourceWriteKind);
    procedure WriteBackError(Sender: TObject; const aId: string;
      aKind: TsgcPlannerSourceWriteKind; E: Exception; var aHandled: Boolean);
  end;

constructor TWriteRules.Create(aLog: TStrings);
begin
  inherited Create;
  FLog := aLog;
end;

procedure TWriteRules.BeforeWriteBack(Sender: TObject; const aId: string;
  aKind: TsgcPlannerSourceWriteKind; var aAllow: Boolean);
begin
  // tasks are never deleted from the table, the planner gets the item back
  if aKind = pwkDelete then
    aAllow := False;
end;

procedure TWriteRules.WriteBackDone(Sender: TObject; const aId: string;
  aKind: TsgcPlannerSourceWriteKind);
begin
  FLog.Add('saved ' + aId);
end;

procedure TWriteRules.WriteBackError(Sender: TObject; const aId: string;
  aKind: TsgcPlannerSourceWriteKind; E: Exception; var aHandled: Boolean);
begin
  // the record was cancelled and the item reverted to the table
  FLog.Add('not saved ' + aId + ': ' + E.Message);
  // aHandled stays True, so the exception is not raised again
end;

procedure BindTwoWay(aSource: TsgcPlannerSource_DataSet;
  aData: TsgcPlannerData; aTasks, aPeople: TDataSet; aRules: TWriteRules);
begin
  aSource.Data := aData;
  aSource.DataSet := aTasks;
  aSource.ResourceDataSet := aPeople;
  // the share of a full time person, a null reads as 1
  aSource.ResourceFields.CapacityField := 'Units';
  aSource.WriteBack := True;
  aSource.LiveUpdates := True;
  // a burst of posts within 200 ms is applied as one resync
  aSource.Throttle := 200;
  // scrolling the table selects the item of the current record
  aSource.FollowCursor := True;
  aSource.OnBeforeWriteBack := aRules.BeforeWriteBack;
  aSource.OnWriteBack := aRules.WriteBackDone;
  aSource.OnWriteBackError := aRules.WriteBackError;
  aSource.Active := True;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Loads the open DataSets and follows them. Default False. |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` | The data to fill. |
| `DataSet: TDataSet` | `TDataSet` | `__property TDataSet * DataSet;` | The items, one record per item. |
| `DependencyDataSet: TDataSet` | `TDataSet` | `__property TDataSet * DependencyDataSet;` | The links: FromField, ToField, KindField (FS, SS, FF, SF or the ordinal) and LagField (working minutes), defaults FromId, ToId, Kind and Lag. |
| `DependencyFields: TsgcPlannerSourceDependencyFields` | [TsgcPlannerSourceDependencyFields](../types/TsgcPlannerSourceDependencyFields.md) | `__property TsgcPlannerSourceDependencyFields * DependencyFields;` | The links: FromField, ToField, KindField (FS, SS, FF, SF or the ordinal) and LagField (working minutes), defaults FromId, ToId, Kind and Lag. |
| `ItemFields: TsgcPlannerSourceItemFields` | [TsgcPlannerSourceItemFields](../types/TsgcPlannerSourceItemFields.md) | `__property TsgcPlannerSourceItemFields * ItemFields;` | The field of each item value: IdField, TitleField, StartField, FinishField, AllDayField, StatusField, ProgressField, ColorField, ParentField, TagsField, ResourcesField, RankField, NotesField, RecurrenceField, DependsOnField, ImageIndexField, FooterField, BorderColorField and BorderWidthField. The defaults are Id, Title, Start, Finish, AllDay, Status, Progress, Color, ParentId, Tags, Resources, Rank, Notes, RecurrenceRule, DependsOn, ImageIndex, Footer, BorderColor and BorderWidth. The last four feed the tile of the Scheduler. See Tile appearance. A name that is empty or not found in the DataSet is ignored. |
| `LiveUpdates: Boolean` | `Boolean` | `__property bool LiveUpdates;` | Follows the posts, inserts, deletes and refreshes of the DataSets. Default True. |
| `ResourceDataSet: TDataSet` | `TDataSet` | `__property TDataSet * ResourceDataSet;` | The resources: IdField, NameField, ColorField, InitialsField and CapacityField, defaults Id, Name, Color, Initials and Capacity. CapacityField fills the Capacity of the resource, and a null gives 1. Read only. |
| `ResourceFields: TsgcPlannerSourceResourceFields` | [TsgcPlannerSourceResourceFields](../types/TsgcPlannerSourceResourceFields.md) | `__property TsgcPlannerSourceResourceFields * ResourceFields;` | The resources: IdField, NameField, ColorField, InitialsField and CapacityField, defaults Id, Name, Color, Initials and Capacity. CapacityField fills the Capacity of the resource, and a null gives 1. Read only. |
| `WriteBack: Boolean` | `Boolean` | `__property bool WriteBack;` | Writes the changes of the data to DataSet and DependencyDataSet. Default True. |
| `Throttle: Integer` | `Integer` | `__property int Throttle;` | The window in milliseconds that coalesces live updates. Default 0, every change at once. Delphi 2010 and later: older compilers ignore it. |
| `FollowCursor: Boolean` | `Boolean` | `__property bool FollowCursor;` | A scroll of DataSet selects the item of the current record. Default False. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforeWriteBack: TsgcPlannerSourceBeforeWriteBackEvent` | [TsgcPlannerSourceBeforeWriteBackEvent](../types/TsgcPlannerSourceBeforeWriteBackEvent.md) | `__property TsgcPlannerSourceBeforeWriteBackEvent OnBeforeWriteBack;` | Before the record of item aId is written. aKind is pwkInsert, pwkUpdate or pwkDelete (TsgcPlannerSourceWriteKind). Set aAllow to False to skip the write and revert the item. |
| `OnLoadItem: TsgcPlannerSourceLoadItemEvent` | [TsgcPlannerSourceLoadItemEvent](../types/TsgcPlannerSourceLoadItemEvent.md) | `__property TsgcPlannerSourceLoadItemEvent OnLoadItem;` | After the mapped fields of a record were copied to its item: aDataSet, on that record, and aItem, so the application can fill other item properties. |
| `OnWriteBack: TsgcPlannerSourceWriteBackEvent` | [TsgcPlannerSourceWriteBackEvent](../types/TsgcPlannerSourceWriteBackEvent.md) | `__property TsgcPlannerSourceWriteBackEvent OnWriteBack;` | After the record of item aId was written. On an insert or an update DataSet is on that record. |
| `OnWriteBackError: TsgcPlannerSourceWriteBackErrorEvent` | [TsgcPlannerSourceWriteBackErrorEvent](../types/TsgcPlannerSourceWriteBackErrorEvent.md) | `__property TsgcPlannerSourceWriteBackErrorEvent OnWriteBackError;` | A Post or Delete raised E. The record was cancelled and the item reverted. aHandled True (the default) swallows the exception, False raises it again. |

## Methods

Delphi

```pascal
procedure Load;
procedure Refresh;
```

C++Builder

```cpp
void __fastcall Load();
void __fastcall Refresh();
```

| Methods | Description |
| --- | --- |
| `Load` | Loads every open DataSet now, Active or not. Nothing happens when Data is nil. |
| `Refresh` | Loads again when Active. |

## Method details

### Load

Loads every open DataSet now, Active or not. Nothing happens when Data is nil.

```pascal
procedure Load;
```

```cpp
void __fastcall Load();
```

### Refresh

Loads again when Active.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

