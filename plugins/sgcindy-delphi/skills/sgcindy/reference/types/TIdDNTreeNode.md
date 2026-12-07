# TIdDNTreeNode

kind: class
unit: IdDNSServer

## Properties

| Delphi | Type |
| --- | --- |
| `ParentNode: TIdDNTreeNode` | [TIdDNTreeNode](./TIdDNTreeNode.md) |
| `CLabel: String` | `String` |
| `RRs: TIdTextModeRRs` | [TIdTextModeRRs](./TIdTextModeRRs.md) |
| `Children[Index : Integer]: TIdDNTreeNode` | [TIdDNTreeNode](./TIdDNTreeNode.md) |
| `ChildIndex: TStrings` | `TStrings` |
| `AutoSortChild: Boolean` | `Boolean` |
| `FullName: string (read-only)` | `string` |
| `FundmentalClass: TIdMWayTreeNodeClass` | [TIdMWayTreeNodeClass](./TIdMWayTreeNodeClass.md) |

## Methods

```pascal
function AddChild : TIdDNTreeNode;
function InsertChild(Index : Integer) : TIdDNTreeNode;
procedure RemoveChild(Index : Integer);
procedure SortChildren;
procedure Clear;
procedure SaveToFile(Filename : String);
function IndexByLabel(CLabel : String): Integer;
function IndexByNode(ANode : TIdDNTreeNode) : Integer;
```

