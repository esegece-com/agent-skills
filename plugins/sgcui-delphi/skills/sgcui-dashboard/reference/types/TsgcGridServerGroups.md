# TsgcGridServerGroups

kind: class
unit: sgcGrid_Server_Group

## Properties

| Delphi | Type |
| --- | --- |
| `SummaryCols[aSlot: Integer]: Integer (read-only)` | `Integer` |
| `Level[aNode: Integer]: Integer (read-only)` | `Integer` |
| `Parent[aNode: Integer]: Integer (read-only)` | `Integer` |
| `Column[aNode: Integer]: Integer (read-only)` | `Integer` |
| `Value[aNode: Integer]: Variant (read-only)` | `Variant` |
| `Text[aNode: Integer]: string (read-only)` | `string` |
| `Blank[aNode: Integer]: Boolean (read-only)` | `Boolean` |
| `RowCount[aNode: Integer]: Integer (read-only)` | `Integer` |
| `FirstRow[aNode: Integer]: Integer (read-only)` | `Integer` |
| `Summaries[aNode, aSlot: Integer]: Variant (read-only)` | `Variant` |
| `Expanded[aNode: Integer]: Boolean (read-only)` | `Boolean` |
| `ChildState[aNode: Integer]: TsgcGridServerChildState (read-only)` | `TsgcGridServerChildState` |
| `FirstChild[aNode: Integer]: Integer (read-only)` | `Integer` |
| `ChildCount[aNode: Integer]: Integer (read-only)` | `Integer` |
| `More[aNode: Integer]: Boolean (read-only)` | `Boolean` |
| `Path[aNode: Integer]: string (read-only)` | `string` |
| `ExpandedDefault: Boolean` | `Boolean` |
| `Segments[aIndex: Integer]: TsgcGridServerSegment (read-only)` | `TsgcGridServerSegment` |

## Methods

```pascal
procedure Lock;
procedure Unlock;
function Levels: Integer;
function Count: Integer;
function SummaryCount: Integer;
procedure SetExpanded(aNode: Integer; aValue: Boolean);
procedure BuildSegments;
function LineCount: Integer;
function SegmentCount: Integer;
function FindSegment(aLine: Integer): Integer;
function LineOfRow(aRow: Integer): Integer;
function LocateRow(aRow: Integer; out aNode: Integer): Boolean;
```

