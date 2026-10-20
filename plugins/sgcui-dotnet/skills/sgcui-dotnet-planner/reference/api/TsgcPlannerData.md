# TsgcPlannerData

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner
host: none (model, shared by every host)
delphi: TsgcPlannerData (unit sgcPlanner_Data)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcPlannerCalendar Calendar { get; set; }` | [TsgcPlannerCalendar](../types/TsgcPlannerCalendar.md) |
| `TsgcPlannerDependencies Dependencies { get; set; }` | [TsgcPlannerDependencies](../types/TsgcPlannerDependencies.md) |
| `string DisplayTimeZone { get; set; }` | `string` |
| `TsgcPlannerItems Items { get; set; }` | [TsgcPlannerItems](../types/TsgcPlannerItems.md) |
| `TsgcPlannerChangeEvent OnChange { get; set; }` | [TsgcPlannerChangeEvent](../types/TsgcPlannerChangeEvent.md) |
| `TsgcPlannerItemChangingEvent OnItemChanging { get; set; }` | [TsgcPlannerItemChangingEvent](../types/TsgcPlannerItemChangingEvent.md) |
| `DateTime ProjectStart { get; set; }` | `DateTime` |
| `long ProjectStartTime { get; set; }` | `long` |
| `TsgcPlannerResources Resources { get; set; }` | [TsgcPlannerResources](../types/TsgcPlannerResources.md) |
| `string SelectedId { get; set; }` | `string` |
| `TsgcPlannerStatuses Statuses { get; set; }` | [TsgcPlannerStatuses](../types/TsgcPlannerStatuses.md) |
| `TsgcPlannerUndoManager Undo { get; set; }` | [TsgcPlannerUndoManager](../types/TsgcPlannerUndoManager.md) |
| `int UpdateCount { get; }` | `int` |
| `long Version { get; }` | `long` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPlannerItem AddItem(string aId)` | [TsgcPlannerItem](../types/TsgcPlannerItem.md) |
| `void AddListener(TsgcPlannerChangeEvent aListener)` | `void` |
| `void BeginUpdate()` | `void` |
| `int ChildrenOf(string aId, ref TsgcPlannerItem[] aList)` | `int` |
| `void Clear()` | `void` |
| `bool DeleteItem(string aId)` | `bool` |
| `void EndUpdate()` | `void` |
| `TsgcPlannerItem FindItem(string aId)` | [TsgcPlannerItem](../types/TsgcPlannerItem.md) |
| `int GetOccurrences(long aStart, long aFinish, ref TsgcPlannerOccurrence[] aList)` | `int` |
| `bool GetRange(out long aStart, out long aFinish)` | `bool` |
| `int IndexOfItem(string aId)` | `int` |
| `bool ItemChanging(object Sender, TsgcPlannerItem aItem, TsgcPlannerItemFields aFields)` | `bool` |
| `void LoadFromFile(string aFileName)` | `void` |
| `void LoadFromJSON(string aText)` | `void` |
| `bool MoveItem(string aId, string aStatus, int aRank)` | `bool` |
| `void RemoveListener(TsgcPlannerChangeEvent aListener)` | `void` |
| `void SaveToFile(string aFileName)` | `void` |
| `string SaveToJSON()` | `string` |
| `void UpdateSummaries()` | `void` |

