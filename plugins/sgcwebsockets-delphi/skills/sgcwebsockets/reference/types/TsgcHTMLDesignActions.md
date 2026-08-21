# TsgcHTMLDesignActions

kind: class
unit: sgcHTMLDesign_Actions

## Properties

| Delphi | Type |
| --- | --- |
| `Items[Index[Index: Integer]: TsgcHTMLDesignAction` | [TsgcHTMLDesignAction](./TsgcHTMLDesignAction.md) |

## Methods

```pascal
function Add: TsgcHTMLDesignAction;
function AddAction(const aSourceNodeID: string; aTrigger: TsgcHTMLDesignTrigger; aKind: TsgcHTMLDesignActionKind; const aTargetNodeID: string = ''): TsgcHTMLDesignAction;
procedure GetActionsFor(const aNodeID: string; aList: TList);
function HasActionsFor(const aNodeID: string): Boolean;
function FindBySource(const aNodeID: string): TsgcHTMLDesignAction;
```

