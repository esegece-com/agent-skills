# TsgcRibbonController

kind: class
unit: sgcToolbar_Ribbon_Controller

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcRibbonModel (read-only)` | [TsgcRibbonModel](./TsgcRibbonModel.md) |
| `Host: IsgcRibbonHost` | [IsgcRibbonHost](./IsgcRibbonHost.md) |
| `Hot: TsgcRibbonHit (read-only)` | [TsgcRibbonHit](./TsgcRibbonHit.md) |
| `Pressed: TsgcRibbonHit (read-only)` | [TsgcRibbonHit](./TsgcRibbonHit.md) |
| `Focused: TsgcRibbonHit (read-only)` | [TsgcRibbonHit](./TsgcRibbonHit.md) |
| `KeyTipMode: TsgcRibbonKeyTipMode (read-only)` | [TsgcRibbonKeyTipMode](./TsgcRibbonKeyTipMode.md) |
| `KeyTipPrefix: string (read-only)` | `string` |
| `PopupTab: Integer (read-only)` | `Integer` |
| `PopupGroup: Integer (read-only)` | `Integer` |
| `WheelChangesTab: Boolean` | `Boolean` |

## Methods

```pascal
procedure MouseDown(aX, aY: Double; aRight: Boolean = False);
procedure MouseMove(aX, aY: Double);
procedure MouseUp(aX, aY: Double; aRight: Boolean = False);
procedure MouseLeave;
procedure DoubleClick(aX, aY: Double);
function Wheel(aX, aY: Double; aDelta: Integer): Boolean;
function KeyDown(aKey: TsgcRibbonKey; aShift: TShiftState): Boolean;
function AltTap: Boolean;
function AltChar(aChar: Char): Boolean;
procedure ExitKeyTips(aRestoreFocus: Boolean = True);
procedure PopupClosed(aCancelled: Boolean = False);
procedure ExecuteItem(aItem: TsgcRibbonItem);
procedure SelectTab(aIndex: Integer);
procedure ToggleMinimized;
function AddToQAT(aItem: TsgcRibbonItem): Boolean;
function RemoveFromQAT(aItem: TsgcRibbonItem): Boolean;
procedure SelectGalleryItem(aItem: TsgcRibbonItem; aIndex: Integer);
procedure ScrollGallery(aItem: TsgcRibbonItem; aRows: Integer);
procedure ScrollBody(aSteps: Integer);
procedure CommitText(aItem: TsgcRibbonItem; const aText: string);
procedure SelectComboItem(aItem: TsgcRibbonItem; aIndex: Integer);
procedure ClickApplicationButton;
procedure ExecuteBackstageCommand(aCommand: TsgcRibbonBackstageCommand);
procedure ClickLauncher(aGroup: TsgcRibbonGroup);
procedure Activate(const aHit: TsgcRibbonHit);
```

