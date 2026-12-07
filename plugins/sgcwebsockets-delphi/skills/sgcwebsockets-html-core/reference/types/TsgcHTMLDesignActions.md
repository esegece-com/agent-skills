# TsgcHTMLDesignActions

kind: class
unit: sgcHTMLDesign_Actions

## Properties

| Delphi | Type |
| --- | --- |
| `Items[Index: Integer]: TsgcHTMLDesignAction` | [TsgcHTMLDesignAction](./TsgcHTMLDesignAction.md) |

## Methods

```pascal
function Add: TsgcHTMLDesignAction;
function AddAction(const aSourceNodeID: string; aTrigger: TsgcHTMLDesignTrigger; aKind: TsgcHTMLDesignActionKind; const aTargetNodeID: string = ''): TsgcHTMLDesignAction;
procedure GetActionsFor(const aNodeID: string; aList: TList; aComponent: TComponent = nil);
function HasActionsFor(const aNodeID: string; aComponent: TComponent = nil): Boolean;
function FindBySource(const aNodeID: string): TsgcHTMLDesignAction;
function FindBySourceComponent(aComponent: TComponent) : TsgcHTMLDesignAction;
procedure ClearComponent(aComponent: TComponent);
```

