# TsgcUIFilterGroup

kind: class
unit: sgcUICore_Filter

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aIndex: Integer]: TsgcUIFilterNode (read-only)` | [TsgcUIFilterNode](./TsgcUIFilterNode.md) |
| `filter: TsgcUIFilter (read-only)` | [TsgcUIFilter](./TsgcUIFilter.md) |
| `Parent: TsgcUIFilterGroup (read-only)` | [TsgcUIFilterGroup](./TsgcUIFilterGroup.md) |
| `Id: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Count: Integer;
function AddCondition(const aFieldName: string; aOperator: TsgcUIFilterOperator; const aValue: string = ''; const aValue2: string = ''): TsgcUIFilterCondition;
function AddGroup(aOperator: TsgcUIFilterGroupOperator = ufgAnd): TsgcUIFilterGroup;
procedure Insert(aIndex: Integer; aNode: TsgcUIFilterNode);
function Extract(aNode: TsgcUIFilterNode): TsgcUIFilterNode;
procedure Delete(aIndex: Integer);
procedure Move(aFromIndex, aToIndex: Integer);
procedure Clear;
function IndexOf(aNode: TsgcUIFilterNode): Integer;
function Index: Integer;
function Level: Integer;
```

