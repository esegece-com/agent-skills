# TsgcPlannerUndoManager

kind: class
unit: sgcPlanner_Undo

## Properties

| Delphi | Type |
| --- | --- |
| `CanUndo: Boolean (read-only)` | `Boolean` |
| `CanRedo: Boolean (read-only)` | `Boolean` |
| `UndoCaption: string (read-only)` | `string` |
| `RedoCaption: string (read-only)` | `string` |
| `UndoCount: Integer (read-only)` | `Integer` |
| `RedoCount: Integer (read-only)` | `Integer` |
| `Recording: Boolean (read-only)` | `Boolean` |
| `Enabled: Boolean` | `Boolean` |
| `Limit: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginGroup(const aCaption: string = '');
procedure EndGroup;
procedure RecordAdd(aItem: TCollectionItem);
procedure RecordDelete(aItem: TCollectionItem);
procedure RecordChange(aItem: TCollectionItem);
procedure RecordMove(aItem: TCollectionItem; aOldIndex: Integer);
function Undo: Boolean;
function Redo: Boolean;
procedure Clear;
```

