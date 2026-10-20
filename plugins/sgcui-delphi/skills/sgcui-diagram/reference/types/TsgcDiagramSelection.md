# TsgcDiagramSelection

kind: class
unit: sgcDiagram_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Items[aIndex: Integer]: TsgcDiagramItem (read-only)` | `TsgcDiagramItem` |

## Methods

```pascal
procedure Add(aItem: TsgcDiagramItem; aWholeGroup: Boolean = True);
procedure Remove(aItem: TsgcDiagramItem; aWholeGroup: Boolean = True);
procedure Toggle(aItem: TsgcDiagramItem; aWholeGroup: Boolean = True);
procedure Clear;
procedure SelectAll;
function Contains(aItem: TsgcDiagramItem): Boolean;
```

