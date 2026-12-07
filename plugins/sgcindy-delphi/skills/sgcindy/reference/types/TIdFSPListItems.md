# TIdFSPListItems

kind: class
unit: IdFSP

## Properties

| Delphi | Type |
| --- | --- |
| `Items[AIndex: Integer]: TIdFSPListItem` | [TIdFSPListItem](./TIdFSPListItem.md) |

## Methods

```pascal
function Add: TIdFSPListItem;
function ParseEntries(const AData : TIdBytes; const ADataLen : UInt32) : Boolean;
function IndexOf(AItem: TIdFSPListItem): Integer;
```

