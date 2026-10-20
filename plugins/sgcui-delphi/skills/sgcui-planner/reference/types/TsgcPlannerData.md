# TsgcPlannerData

kind: class
unit: sgcPlanner_Data

## Properties

| Delphi | Type |
| --- | --- |
| `SelectedId: string` | `string` |
| `Version: Int64 (read-only)` | `Int64` |
| `UpdateCount: Integer (read-only)` | `Integer` |
| `ProjectStartTime: TsgcPlannerTime` | `TsgcPlannerTime` |
| `Items: TsgcPlannerItems` | [TsgcPlannerItems](./TsgcPlannerItems.md) |
| `Resources: TsgcPlannerResources` | [TsgcPlannerResources](./TsgcPlannerResources.md) |
| `Statuses: TsgcPlannerStatuses` | [TsgcPlannerStatuses](./TsgcPlannerStatuses.md) |
| `Dependencies: TsgcPlannerDependencies` | [TsgcPlannerDependencies](./TsgcPlannerDependencies.md) |
| `Calendar: TsgcPlannerCalendar` | [TsgcPlannerCalendar](./TsgcPlannerCalendar.md) |
| `ProjectStart: TDateTime` | `TDateTime` |
| `DisplayTimeZone: string` | `string` |
| `Undo: TsgcPlannerUndoManager` | [TsgcPlannerUndoManager](./TsgcPlannerUndoManager.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TsgcPlannerChangeEvent` | [TsgcPlannerChangeEvent](./TsgcPlannerChangeEvent.md) |
| `OnItemChanging: TsgcPlannerItemChangingEvent` | [TsgcPlannerItemChangingEvent](./TsgcPlannerItemChangingEvent.md) |

## Methods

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

