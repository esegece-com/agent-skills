# TsgcNavigationBreadcrumbController

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `bool Editing { get; }` | `bool` |
| `IsgcNavigationBreadcrumbHost Host { get; set; }` | [IsgcNavigationBreadcrumbHost](IsgcNavigationBreadcrumbHost.md) |
| `TsgcNavigationBreadcrumbList List { get; }` | [TsgcNavigationBreadcrumbList](TsgcNavigationBreadcrumbList.md) |
| `int ListSegment { get; }` | `int` |
| `TsgcNavigationBreadcrumbModel Model { get; }` | [TsgcNavigationBreadcrumbModel](TsgcNavigationBreadcrumbModel.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool BeginEdit()` | `bool` |
| `void CancelEdit()` | `void` |
| `bool EndEdit(string aText, bool aAccept)` | `bool` |
| `bool KeyDown(TsgcNavigationBreadcrumbKey aKey, TsgcNavigationBreadcrumbShiftState aShift, bool aRightToLeft)` | `bool` |
| `void ListItemClick(int aItemIndex)` | `void` |
| `void MouseDown(double aX, double aY, TsgcNavigationBreadcrumbShiftState aShift)` | `void` |
| `void MouseLeave()` | `void` |
| `void MouseMove(double aX, double aY, TsgcNavigationBreadcrumbShiftState aShift)` | `void` |
| `void MouseUp(double aX, double aY, TsgcNavigationBreadcrumbShiftState aShift)` | `void` |
| `bool OpenChildren(int aIndex)` | `bool` |
| `bool OpenOverflow()` | `bool` |

