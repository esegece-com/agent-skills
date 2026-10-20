# TsgcGridTreeBuilder

kind: class
unit: sgcGrid_Tree

## Properties

| Delphi | Type |
| --- | --- |
| `Active: Boolean (read-only)` | `Boolean` |
| `RowCount: Integer (read-only)` | `Integer` |
| `RootCount: Integer (read-only)` | `Integer` |
| `MaxDepth: Integer (read-only)` | `Integer` |
| `KeyColumn: Integer (read-only)` | `Integer` |
| `ParentColumn: Integer (read-only)` | `Integer` |
| `TreeColumn: Integer (read-only)` | `Integer` |
| `DefaultExpanded: Boolean` | `Boolean` |

## Methods

```pascal
procedure Clear;
procedure Build(aData: TsgcGridData; aOptions: TsgcGridTreeOptions);
procedure Flatten;
function OrderedRow(aIndex: Integer): Integer;
function Position(aRow: Integer): Integer;
function Depth(aRow: Integer): Integer;
function ParentRow(aRow: Integer): Integer;
function ChildCount(aRow: Integer): Integer;
function HasChildren(aRow: Integer): Boolean;
function DescendantCount(aRow: Integer): Integer;
function Key(aRow: Integer): string;
function RowOfKey(const aKey: string): Integer;
function Expanded(aRow: Integer): Boolean;
procedure SetExpanded(aRow: Integer; aExpanded: Boolean);
function ExpandedByKey(const aKey: string): Boolean;
procedure SetExpandedByKey(const aKey: string; aExpanded: Boolean);
procedure ExpandAll;
procedure CollapseAll;
function VisibleCount: Integer;
function VisibleRow(aIndex: Integer): Integer;
```

