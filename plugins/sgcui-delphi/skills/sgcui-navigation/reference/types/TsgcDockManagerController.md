# TsgcDockManagerController

kind: class
unit: sgcNavigation_Dock_Controller

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcDockManagerModel (read-only)` | [TsgcDockManagerModel](./TsgcDockManagerModel.md) |
| `Host: IsgcDockManagerHost` | [IsgcDockManagerHost](./IsgcDockManagerHost.md) |
| `SiteWidth: Integer` | `Integer` |
| `SiteHeight: Integer` | `Integer` |
| `Scale: Double` | `Double` |
| `RightToLeft: Boolean` | `Boolean` |
| `Dragging: Boolean (read-only)` | `Boolean` |
| `DragTarget: TsgcDockTarget (read-only)` | [TsgcDockTarget](./TsgcDockTarget.md) |
| `HotHit: TsgcDockHit (read-only)` | [TsgcDockHit](./TsgcDockHit.md) |

## Methods

```pascal
procedure MouseDown(aHost: Integer; aX, aY: Double; aButton: TsgcNavigationTabMouseButton; aShift: TShiftState);
procedure MouseMove(aHost: Integer; aX, aY: Double; aShift: TShiftState);
procedure MouseUp(aHost: Integer; aX, aY: Double; aButton: TsgcNavigationTabMouseButton; aShift: TShiftState);
procedure MouseLeave(aHost: Integer);
procedure DoubleClick(aHost: Integer; aX, aY: Double);
procedure Timer(aId: Integer);
function KeyDown(aKey: TsgcDockKey; aShift: TShiftState; aRightToLeft: Boolean = False): Boolean;
procedure FocusChanged(aPanel: TsgcDockPanel);
procedure Sync;
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
```

