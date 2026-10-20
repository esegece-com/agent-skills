# TsgcPlannerData

unit: sgcPlanner_Data

Add `sgcPlanner_Data` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SelectedId: string` | `string` | `__property UnicodeString SelectedId;` |
| `Version: Int64 (read-only)` | `Int64` | `__property long long Version /* read-only */;` |
| `UpdateCount: Integer (read-only)` | `Integer` | `__property int UpdateCount /* read-only */;` |
| `ProjectStartTime: TsgcPlannerTime` | `TsgcPlannerTime` | `__property TsgcPlannerTime ProjectStartTime;` |
| `Items: TsgcPlannerItems` | [TsgcPlannerItems](../types/TsgcPlannerItems.md) | `__property TsgcPlannerItems * Items;` |
| `Resources: TsgcPlannerResources` | [TsgcPlannerResources](../types/TsgcPlannerResources.md) | `__property TsgcPlannerResources * Resources;` |
| `Statuses: TsgcPlannerStatuses` | [TsgcPlannerStatuses](../types/TsgcPlannerStatuses.md) | `__property TsgcPlannerStatuses * Statuses;` |
| `Dependencies: TsgcPlannerDependencies` | [TsgcPlannerDependencies](../types/TsgcPlannerDependencies.md) | `__property TsgcPlannerDependencies * Dependencies;` |
| `Calendar: TsgcPlannerCalendar` | [TsgcPlannerCalendar](../types/TsgcPlannerCalendar.md) | `__property TsgcPlannerCalendar * Calendar;` |
| `ProjectStart: TDateTime` | `TDateTime` | `__property System::TDateTime ProjectStart;` |
| `DisplayTimeZone: string` | `string` | `__property UnicodeString DisplayTimeZone;` |
| `Undo: TsgcPlannerUndoManager` | [TsgcPlannerUndoManager](../types/TsgcPlannerUndoManager.md) | `__property TsgcPlannerUndoManager * Undo;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnChange: TsgcPlannerChangeEvent` | [TsgcPlannerChangeEvent](../types/TsgcPlannerChangeEvent.md) | `__property TsgcPlannerChangeEvent OnChange;` |
| `OnItemChanging: TsgcPlannerItemChangingEvent` | [TsgcPlannerItemChangingEvent](../types/TsgcPlannerItemChangingEvent.md) | `__property TsgcPlannerItemChangingEvent OnItemChanging;` |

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

