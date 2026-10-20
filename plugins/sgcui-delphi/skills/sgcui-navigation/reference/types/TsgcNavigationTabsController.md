# TsgcNavigationTabsController

kind: class
unit: sgcNavigation_Tabs

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcNavigationTabsModel (read-only)` | [TsgcNavigationTabsModel](./TsgcNavigationTabsModel.md) |
| `Host: IsgcNavigationTabsHost` | [IsgcNavigationTabsHost](./IsgcNavigationTabsHost.md) |
| `HandleCloseShortcuts: Boolean` | `Boolean` |
| `Dragging: Boolean (read-only)` | `Boolean` |
| `DragIndex: Integer (read-only)` | `Integer` |
| `InsertIndex: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure MouseDown(aX, aY: Double; aButton: TsgcNavigationTabMouseButton; aShift: TShiftState);
procedure MouseMove(aX, aY: Double; aShift: TShiftState);
procedure MouseUp(aX, aY: Double; aButton: TsgcNavigationTabMouseButton; aShift: TShiftState);
procedure MouseLeave;
procedure CancelDrag;
function KeyDown(aKey: TsgcNavigationTabKey; aShift: TShiftState; aRightToLeft: Boolean = False): Boolean;
```

