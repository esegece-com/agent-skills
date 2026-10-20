# TsgcGridLineView

kind: class
unit: sgcGrid_Lines

## Properties

| Delphi | Type |
| --- | --- |
| `TreeOptions: TsgcGridTreeOptions` | [TsgcGridTreeOptions](./TsgcGridTreeOptions.md) |
| `DetailOptions: TsgcGridDetailOptions` | [TsgcGridDetailOptions](./TsgcGridDetailOptions.md) |
| `Tree: TsgcGridTreeBuilder (read-only)` | [TsgcGridTreeBuilder](./TsgcGridTreeBuilder.md) |
| `Detail: TsgcGridDetailSet (read-only)` | [TsgcGridDetailSet](./TsgcGridDetailSet.md) |
| `ServerGroupTree: TsgcGridServerGroups (read-only)` | [TsgcGridServerGroups](./TsgcGridServerGroups.md) |
| `Data: TsgcGridData (read-only)` | [TsgcGridData](./TsgcGridData.md) |
| `GroupsExpanded: Boolean` | `Boolean` |

## Methods

```pascal
procedure Update;
procedure Invalidate;
function Identity: Boolean;
function Count: Integer;
function Kind(aLine: Integer): TsgcGridLineKind;
function Row(aLine: Integer): Integer;
function Level(aLine: Integer): Integer;
function Group(aLine: Integer): Integer;
function Expandable(aLine: Integer): Boolean;
function Expanded(aLine: Integer): Boolean;
function LineOfRow(aRow: Integer): Integer;
function GroupLevels: Integer;
function GroupCount: Integer;
function GroupInfo(aGroup: Integer): TsgcGridGroupInfo;
function GroupSummary(aGroup, aCol: Integer): Variant;
procedure GroupBy(const aFieldNames: array of string);
procedure ClearGrouping;
procedure SetGroupExpanded(aGroup: Integer; aExpanded: Boolean);
function ToggleLine(aLine: Integer): Boolean;
procedure ExpandAll;
procedure CollapseAll;
function FlattenAll: TsgcGridFlatLines;
function TreeMode: Boolean;
function NodeExpanded(aRow: Integer): Boolean;
procedure SetNodeExpanded(aRow: Integer; aExpanded: Boolean);
function DetailExpandable(aRow: Integer): Boolean;
function DetailExpanded(aRow: Integer): Boolean;
procedure SetDetailExpanded(aRow: Integer; aExpanded: Boolean);
function ToggleDetail(aLine: Integer): Boolean;
function DetailView(aRow: Integer): TsgcGridDetailView;
function DetailIndex(aLine: Integer): Integer;
```

