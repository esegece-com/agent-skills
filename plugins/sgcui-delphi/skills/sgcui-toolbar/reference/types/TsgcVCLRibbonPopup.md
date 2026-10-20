# TsgcVCLRibbonPopup

kind: class
unit: sgcToolbar_Ribbon_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Kind: TsgcVCLRibbonPopupKind (read-only)` | [TsgcVCLRibbonPopupKind](./TsgcVCLRibbonPopupKind.md) |
| `Group: TsgcRibbonGroup (read-only)` | [TsgcRibbonGroup](./TsgcRibbonGroup.md) |
| `Item: TsgcRibbonItem (read-only)` | [TsgcRibbonItem](./TsgcRibbonItem.md) |
| `Body: TsgcVCLRibbonPopupBody (read-only)` | [TsgcVCLRibbonPopupBody](./TsgcVCLRibbonPopupBody.md) |
| `List: TListBox (read-only)` | `TListBox` |
| `Controller: TsgcRibbonController (read-only)` | [TsgcRibbonController](./TsgcRibbonController.md) |

## Methods

```pascal
constructor CreateNew(aOwner: TComponent; Dummy: Integer = 0);
procedure ShowPopup(aKind: TsgcVCLRibbonPopupKind; aGroup: TsgcRibbonGroup; aItem: TsgcRibbonItem; const aAnchor: TRect; aBelow: Boolean);
procedure ClosePopup(aCancelled: Boolean; aNotify: Boolean = True);
procedure ClickAt(X, Y: Integer);
function HitAtPos(X, Y: Integer): TsgcRibbonHit;
```

