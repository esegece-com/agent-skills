# TsgcLayoutItems

kind: class
unit: sgcEditors_Layout

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcLayoutModel (read-only)` | [TsgcLayoutModel](./TsgcLayoutModel.md) |
| `Items[Index: Integer]: TsgcLayoutItem` | [TsgcLayoutItem](./TsgcLayoutItem.md) |

## Methods

```pascal
function Add: TsgcLayoutItem;
function AddGroup(const aCaption: string): TsgcLayoutItem;
function AddTabs: TsgcLayoutItem;
function AddSpace: TsgcLayoutItem;
function AddSeparator: TsgcLayoutItem;
function AddLabel(const aCaption: string): TsgcLayoutItem;
function ParentItem: TsgcLayoutItem;
```

