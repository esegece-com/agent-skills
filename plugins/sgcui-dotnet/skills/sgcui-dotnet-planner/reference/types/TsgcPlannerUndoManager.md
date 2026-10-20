# TsgcPlannerUndoManager

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `bool CanRedo { get; }` | `bool` |
| `bool CanUndo { get; }` | `bool` |
| `bool Enabled { get; set; }` | `bool` |
| `int Limit { get; set; }` | `int` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `bool Recording { get; }` | `bool` |
| `string RedoCaption { get; }` | `string` |
| `int RedoCount { get; }` | `int` |
| `string UndoCaption { get; }` | `string` |
| `int UndoCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcPlannerUndoManager aSource)` | `void` |
| `void BeginGroup(string aCaption)` | `void` |
| `void Clear()` | `void` |
| `void EndGroup()` | `void` |
| `void RecordAdd(TsgcPlannerCollectionItem aItem)` | `void` |
| `void RecordChange(TsgcPlannerCollectionItem aItem)` | `void` |
| `void RecordDelete(TsgcPlannerCollectionItem aItem)` | `void` |
| `void RecordMove(TsgcPlannerCollectionItem aItem, int aOldIndex)` | `void` |
| `bool Redo()` | `bool` |
| `bool Undo()` | `bool` |

