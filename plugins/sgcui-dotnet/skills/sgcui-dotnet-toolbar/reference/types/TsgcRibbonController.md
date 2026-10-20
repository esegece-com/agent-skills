# TsgcRibbonController

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Properties

| Property | Type |
| --- | --- |
| `TsgcRibbonHit Focused { get; }` | [TsgcRibbonHit](TsgcRibbonHit.md) |
| `IsgcRibbonHost Host { get; set; }` | [IsgcRibbonHost](IsgcRibbonHost.md) |
| `TsgcRibbonHit Hot { get; }` | [TsgcRibbonHit](TsgcRibbonHit.md) |
| `TsgcRibbonKeyTipMode KeyTipMode { get; }` | [TsgcRibbonKeyTipMode](TsgcRibbonKeyTipMode.md) |
| `string KeyTipPrefix { get; }` | `string` |
| `TsgcRibbonModel Model { get; }` | [TsgcRibbonModel](TsgcRibbonModel.md) |
| `int PopupGroup { get; }` | `int` |
| `int PopupTab { get; }` | `int` |
| `TsgcRibbonHit Pressed { get; }` | [TsgcRibbonHit](TsgcRibbonHit.md) |
| `bool WheelChangesTab { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Activate(TsgcRibbonHit aHit)` | `void` |
| `bool AddToQAT(TsgcRibbonItem aItem)` | `bool` |
| `bool AltChar(char aChar)` | `bool` |
| `bool AltTap()` | `bool` |
| `void ClickApplicationButton()` | `void` |
| `void ClickLauncher(TsgcRibbonGroup aGroup)` | `void` |
| `void CommitText(TsgcRibbonItem aItem, string aText)` | `void` |
| `void DoubleClick(double aX, double aY)` | `void` |
| `void ExecuteBackstageCommand(TsgcRibbonBackstageCommand aCommand)` | `void` |
| `void ExecuteItem(TsgcRibbonItem aItem)` | `void` |
| `void ExitKeyTips(bool aRestoreFocus)` | `void` |
| `bool KeyDown(TsgcRibbonKey aKey, TsgcRibbonShiftState aShift)` | `bool` |
| `void MouseDown(double aX, double aY, bool aRight)` | `void` |
| `void MouseLeave()` | `void` |
| `void MouseMove(double aX, double aY)` | `void` |
| `void MouseUp(double aX, double aY, bool aRight)` | `void` |
| `void PopupClosed(bool aCancelled)` | `void` |
| `bool RemoveFromQAT(TsgcRibbonItem aItem)` | `bool` |
| `void ScrollBody(int aSteps)` | `void` |
| `void ScrollGallery(TsgcRibbonItem aItem, int aRows)` | `void` |
| `void SelectComboItem(TsgcRibbonItem aItem, int aIndex)` | `void` |
| `void SelectGalleryItem(TsgcRibbonItem aItem, int aIndex)` | `void` |
| `void SelectTab(int aIndex)` | `void` |
| `void ToggleMinimized()` | `void` |
| `bool Wheel(double aX, double aY, int aDelta)` | `bool` |

