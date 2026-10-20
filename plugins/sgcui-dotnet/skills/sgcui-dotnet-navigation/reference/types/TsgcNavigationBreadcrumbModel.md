# TsgcNavigationBreadcrumbModel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AutoTruncate { get; set; }` | `bool` |
| `bool EditReadOnly { get; set; }` | `bool` |
| `int FocusedIndex { get; set; }` | `int` |
| `int HotIndex { get; }` | `int` |
| `TsgcNavigationBreadcrumbHitKind HotKind { get; }` | [TsgcNavigationBreadcrumbHitKind](TsgcNavigationBreadcrumbHitKind.md) |
| `int LayoutHeight { get; }` | `int` |
| `double LayoutScale { get; }` | `double` |
| `int LayoutWidth { get; }` | `int` |
| `TsgcNavigationModel NavigationModel { get; set; }` | [TsgcNavigationModel](TsgcNavigationModel.md) |
| `int OverflowCount { get; }` | `int` |
| `TsgcUIRect OverflowRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `object Owner { get; }` | `object` |
| `string Path { get; set; }` | `string` |
| `string PathDelimiter { get; set; }` | `string` |
| `int PressedIndex { get; }` | `int` |
| `TsgcNavigationBreadcrumbHitKind PressedKind { get; }` | [TsgcNavigationBreadcrumbHitKind](TsgcNavigationBreadcrumbHitKind.md) |
| `TsgcNavigationBreadcrumbSegments Segments { get; set; }` | [TsgcNavigationBreadcrumbSegments](TsgcNavigationBreadcrumbSegments.md) |
| `bool ShowFocus { get; set; }` | `bool` |
| `bool ShowRootIcon { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnChange` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `OnGetChildren` | [TsgcNavigationBreadcrumbChildrenEvent](TsgcNavigationBreadcrumbChildrenEvent.md) |
| `OnListItemClick` | [TsgcNavigationBreadcrumbListItemEvent](TsgcNavigationBreadcrumbListItemEvent.md) |
| `OnPathEdit` | [TsgcNavigationBreadcrumbPathEditEvent](TsgcNavigationBreadcrumbPathEditEvent.md) |
| `OnSegmentClick` | [TsgcNavigationBreadcrumbSegmentEvent](TsgcNavigationBreadcrumbSegmentEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ApplyPath(string aPath)` | `void` |
| `void Assign(object Source)` | `void` |
| `bool ClickSegment(int aIndex)` | `bool` |
| `bool EditPath(string aText)` | `bool` |
| `int FirstFocusable()` | `int` |
| `uint GetAccent()` | `uint` |
| `void GetChildren(int aSegment, TsgcNavigationBreadcrumbList aList)` | `void` |
| `void GetOverflowSegments(TsgcNavigationBreadcrumbList aList)` | `void` |
| `TsgcNavigationBreadcrumbHit HitTest(double aX, double aY)` | [TsgcNavigationBreadcrumbHit](TsgcNavigationBreadcrumbHit.md) |
| `bool IsFocusable(int aIndex)` | `bool` |
| `int LastFocusable()` | `int` |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas aCanvas)` | `void` |
| `void ListItemClick(int aSegmentIndex, int aItemIndex, TsgcNavigationBreadcrumbList aItems)` | `void` |
| `int NextFocusable(int aIndex)` | `int` |
| `int PrevFocusable(int aIndex)` | `int` |
| `void SetHot(int aIndex, TsgcNavigationBreadcrumbHitKind aKind)` | `void` |
| `void SetPressed(int aIndex, TsgcNavigationBreadcrumbHitKind aKind)` | `void` |
| `void UpdateFromNavigation()` | `void` |

