# TsgcNavigationBreadcrumbModel

kind: class
unit: sgcNavigation_Breadcrumb

## Properties

| Delphi | Type |
| --- | --- |
| `HotIndex: Integer (read-only)` | `Integer` |
| `HotKind: TsgcNavigationBreadcrumbHitKind (read-only)` | [TsgcNavigationBreadcrumbHitKind](./TsgcNavigationBreadcrumbHitKind.md) |
| `PressedIndex: Integer (read-only)` | `Integer` |
| `PressedKind: TsgcNavigationBreadcrumbHitKind (read-only)` | [TsgcNavigationBreadcrumbHitKind](./TsgcNavigationBreadcrumbHitKind.md) |
| `FocusedIndex: Integer` | `Integer` |
| `ShowFocus: Boolean` | `Boolean` |
| `OverflowCount: Integer (read-only)` | `Integer` |
| `OverflowRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `LayoutWidth: Integer (read-only)` | `Integer` |
| `LayoutHeight: Integer (read-only)` | `Integer` |
| `LayoutScale: Double (read-only)` | `Double` |
| `Path: string` | `string` |
| `NavigationModel: TsgcNavigationModel` | [TsgcNavigationModel](./TsgcNavigationModel.md) |
| `Segments: TsgcNavigationBreadcrumbSegments` | [TsgcNavigationBreadcrumbSegments](./TsgcNavigationBreadcrumbSegments.md) |
| `PathDelimiter: string` | `string` |
| `AutoTruncate: Boolean` | `Boolean` |
| `ShowRootIcon: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnSegmentClick: TsgcNavigationBreadcrumbSegmentEvent` | [TsgcNavigationBreadcrumbSegmentEvent](./TsgcNavigationBreadcrumbSegmentEvent.md) |
| `OnGetChildren: TsgcNavigationBreadcrumbChildrenEvent` | [TsgcNavigationBreadcrumbChildrenEvent](./TsgcNavigationBreadcrumbChildrenEvent.md) |
| `OnPathEdit: TsgcNavigationBreadcrumbPathEditEvent` | [TsgcNavigationBreadcrumbPathEditEvent](./TsgcNavigationBreadcrumbPathEditEvent.md) |
| `OnListItemClick: TsgcNavigationBreadcrumbListItemEvent` | [TsgcNavigationBreadcrumbListItemEvent](./TsgcNavigationBreadcrumbListItemEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function GetNamePath: string;
procedure Layout(aWidth, aHeight: Integer; aScale: Double = 1; aCanvas: TsgcUICanvas = nil);
function HitTest(aX, aY: Double): TsgcNavigationBreadcrumbHit;
procedure UpdateFromNavigation;
procedure GetChildren(aSegment: Integer; aList: TStrings);
procedure GetOverflowSegments(aList: TStrings);
function ClickSegment(aIndex: Integer): Boolean;
procedure ListItemClick(aSegmentIndex, aItemIndex: Integer; aItems: TStrings);
procedure ApplyPath(const aPath: string);
function EditPath(const aText: string): Boolean;
function IsFocusable(aIndex: Integer): Boolean;
function NextFocusable(aIndex: Integer): Integer;
function PrevFocusable(aIndex: Integer): Integer;
function FirstFocusable: Integer;
function LastFocusable: Integer;
procedure SetHot(aIndex: Integer; aKind: TsgcNavigationBreadcrumbHitKind);
procedure SetPressed(aIndex: Integer; aKind: TsgcNavigationBreadcrumbHitKind);
function GetAccent: TsgcUIColor;
```

