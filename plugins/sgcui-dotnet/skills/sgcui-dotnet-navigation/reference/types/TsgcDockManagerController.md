# TsgcDockManagerController

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `TsgcDockTarget DragTarget { get; }` | [TsgcDockTarget](TsgcDockTarget.md) |
| `bool Dragging { get; }` | `bool` |
| `IsgcDockManagerHost Host { get; set; }` | [IsgcDockManagerHost](IsgcDockManagerHost.md) |
| `TsgcDockHit HotHit { get; }` | [TsgcDockHit](TsgcDockHit.md) |
| `TsgcDockManagerModel Model { get; }` | [TsgcDockManagerModel](TsgcDockManagerModel.md) |
| `bool RightToLeft { get; set; }` | `bool` |
| `double Scale { get; set; }` | `double` |
| `int SiteHeight { get; set; }` | `int` |
| `int SiteWidth { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `int CommandCount()` | `int` |
| `void DoubleClick(int aHost, double aX, double aY)` | `void` |
| `bool ExecuteCommand(int aIndex)` | `bool` |
| `void FocusChanged(TsgcDockPanel aPanel)` | `void` |
| `bool GetCommand(int aIndex, ref TsgcUICommandInfo aInfo)` | `bool` |
| `bool KeyDown(TsgcDockKey aKey, TsgcNavigationTabShiftState aShift, bool aRightToLeft)` | `bool` |
| `void MouseDown(int aHost, double aX, double aY, TsgcNavigationTabMouseButton aButton, TsgcNavigationTabShiftState aShift)` | `void` |
| `void MouseLeave(int aHost)` | `void` |
| `void MouseMove(int aHost, double aX, double aY, TsgcNavigationTabShiftState aShift)` | `void` |
| `void MouseUp(int aHost, double aX, double aY, TsgcNavigationTabMouseButton aButton, TsgcNavigationTabShiftState aShift)` | `void` |
| `void Sync()` | `void` |
| `void Timer(int aId)` | `void` |

