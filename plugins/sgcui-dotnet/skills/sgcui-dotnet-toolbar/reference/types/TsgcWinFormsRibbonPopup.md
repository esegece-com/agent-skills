# TsgcWinFormsRibbonPopup

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.WinForms

## Properties

| Property | Type |
| --- | --- |
| `TsgcWinFormsRibbonPopupBody Body { get; }` | `TsgcWinFormsRibbonPopupBody` |
| `TsgcRibbonController Controller { get; }` | [TsgcRibbonController](TsgcRibbonController.md) |
| `ToolStripDropDown DropDown { get; }` | `ToolStripDropDown` |
| `TsgcRibbonGroup Group { get; }` | [TsgcRibbonGroup](TsgcRibbonGroup.md) |
| `TsgcRibbonItem Item { get; }` | [TsgcRibbonItem](TsgcRibbonItem.md) |
| `TsgcWinFormsRibbonPopupKind Kind { get; }` | [TsgcWinFormsRibbonPopupKind](TsgcWinFormsRibbonPopupKind.md) |
| `ListBox List { get; }` | `ListBox` |
| `bool Visible { get; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void ClickAt(int X, int Y)` | `void` |
| `void ClosePopup(bool aCancelled, bool aNotify)` | `void` |
| `void Dispose()` | `void` |
| `TsgcRibbonHit HitAtPos(int X, int Y)` | [TsgcRibbonHit](TsgcRibbonHit.md) |
| `void SelectListItem(int aIndex)` | `void` |
| `void ShowPopup(TsgcWinFormsRibbonPopupKind aKind, TsgcRibbonGroup aGroup, TsgcRibbonItem aItem, Rectangle aAnchor, bool aBelow)` | `void` |

