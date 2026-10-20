# TsgcReportDesignUndo

kind: class
unit: sgcReportDesign_Undo

## Properties

| Delphi | Type |
| --- | --- |
| `Report: TsgcReport (read-only)` | `TsgcReport` |
| `Limit: Integer` | `Integer` |
| `MaxBytes: Int64` | `Int64` |
| `UndoCount: Integer (read-only)` | `Integer` |
| `RedoCount: Integer (read-only)` | `Integer` |
| `UsedBytes: Int64 (read-only)` | `Int64` |
| `PoolCount: Integer (read-only)` | `Integer` |
| `PoolBytes: Int64 (read-only)` | `Int64` |
| `InTransaction: Boolean (read-only)` | `Boolean` |
| `Restoring: Boolean (read-only)` | `Boolean` |

## Methods

```pascal
function Snapshot: string;
function Expand(const aSnapshot: string): string;
procedure Restore(const aSnapshot: string);
procedure BeginTransaction(const aCaption: string; aSelection: TStrings);
function EndTransaction(aSelection: TStrings): Boolean;
procedure ChangedOutside;
function Undo(aSelection: TStrings): Boolean;
function Redo(aSelection: TStrings): Boolean;
function CanUndo: Boolean;
function CanRedo: Boolean;
function UndoCaption: string;
function RedoCaption: string;
procedure Clear;
```

