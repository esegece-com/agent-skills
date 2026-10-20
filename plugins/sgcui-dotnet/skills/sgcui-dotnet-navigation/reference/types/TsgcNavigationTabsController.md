# TsgcNavigationTabsController

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `int DragIndex { get; }` | `int` |
| `bool Dragging { get; }` | `bool` |
| `bool HandleCloseShortcuts { get; set; }` | `bool` |
| `IsgcNavigationTabsHost Host { get; set; }` | [IsgcNavigationTabsHost](IsgcNavigationTabsHost.md) |
| `int InsertIndex { get; }` | `int` |
| `TsgcNavigationTabsModel Model { get; }` | [TsgcNavigationTabsModel](TsgcNavigationTabsModel.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void CancelDrag()` | `void` |
| `bool KeyDown(TsgcNavigationTabKey aKey, TsgcNavigationTabShiftState aShift, bool aRightToLeft)` | `bool` |
| `void MouseDown(double aX, double aY, TsgcNavigationTabMouseButton aButton, TsgcNavigationTabShiftState aShift)` | `void` |
| `void MouseLeave()` | `void` |
| `void MouseMove(double aX, double aY, TsgcNavigationTabShiftState aShift)` | `void` |
| `void MouseUp(double aX, double aY, TsgcNavigationTabMouseButton aButton, TsgcNavigationTabShiftState aShift)` | `void` |

