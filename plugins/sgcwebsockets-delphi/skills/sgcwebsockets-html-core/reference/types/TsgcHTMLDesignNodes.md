# TsgcHTMLDesignNodes

kind: class
unit: sgcHTMLDesign_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Items[Index[Index: Integer]: TsgcHTMLDesignNode` | [TsgcHTMLDesignNode](./TsgcHTMLDesignNode.md) |

## Methods

```pascal
function Add: TsgcHTMLDesignNode;
function AddNode(aKind: TsgcHTMLDesignNodeKind; const aParentID: string) : TsgcHTMLDesignNode;
function AddComponent(aComponent: TsgcHTMLComponent; const aParentID: string = ''; const aSlot: string = '') : TsgcHTMLDesignNode;
function FindByNodeID(const aNodeID: string): TsgcHTMLDesignNode;
function FindByComponent(aComponent: TsgcHTMLComponent): TsgcHTMLDesignNode;
function IndexOfNodeID(const aNodeID: string): Integer;
procedure GetChildren(const aParentID, aSlot: string; aList: TList);
function HasChildren(const aParentID: string): Boolean;
function NewNodeID: string;
procedure RemoveNode(const aNodeID: string; aRecursive: Boolean = True);
procedure ClearComponent(aComponent: TComponent);
```

