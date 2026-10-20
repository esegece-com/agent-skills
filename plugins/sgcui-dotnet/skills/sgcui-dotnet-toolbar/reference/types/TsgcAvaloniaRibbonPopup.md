# TsgcAvaloniaRibbonPopup

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.Avalonia

## Properties

| Property | Type |
| --- | --- |
| `TsgcAvaloniaRibbonPopupBody Body { get; }` | `TsgcAvaloniaRibbonPopupBody` |
| `TsgcRibbonController Controller { get; }` | [TsgcRibbonController](TsgcRibbonController.md) |
| `Border Frame { get; }` | `Border` |
| `TsgcRibbonGroup Group { get; }` | [TsgcRibbonGroup](TsgcRibbonGroup.md) |
| `TsgcRibbonItem Item { get; }` | [TsgcRibbonItem](TsgcRibbonItem.md) |
| `TsgcAvaloniaRibbonPopupKind Kind { get; }` | [TsgcAvaloniaRibbonPopupKind](TsgcAvaloniaRibbonPopupKind.md) |
| `ListBox List { get; }` | `ListBox` |
| `Popup Popup { get; }` | `Popup` |
| `bool Visible { get; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void ClickAt(double X, double Y)` | `void` |
| `void ClosePopup(bool aCancelled, bool aNotify)` | `void` |
| `TsgcRibbonHit HitAtPos(double X, double Y)` | [TsgcRibbonHit](TsgcRibbonHit.md) |
| `void SelectListItem(int aIndex)` | `void` |
| `void ShowPopup(TsgcAvaloniaRibbonPopupKind aKind, TsgcRibbonGroup aGroup, TsgcRibbonItem aItem, TsgcUIRect aAnchor, bool aBelow)` | `void` |

