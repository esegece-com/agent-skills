# TsgcNavigationTabsModel

kind: class
unit: sgcNavigation_Tabs

## Properties

| Delphi | Type |
| --- | --- |
| `HotIndex: Integer (read-only)` | `Integer` |
| `HotKind: TsgcNavigationTabHitKind (read-only)` | [TsgcNavigationTabHitKind](./TsgcNavigationTabHitKind.md) |
| `PressedIndex: Integer (read-only)` | `Integer` |
| `PressedKind: TsgcNavigationTabHitKind (read-only)` | [TsgcNavigationTabHitKind](./TsgcNavigationTabHitKind.md) |
| `FocusedIndex: Integer` | `Integer` |
| `ShowFocus: Boolean` | `Boolean` |
| `DragIndex: Integer (read-only)` | `Integer` |
| `InsertIndex: Integer (read-only)` | `Integer` |
| `ScrollOffset: Double` | `Double` |
| `Overflow: Boolean (read-only)` | `Boolean` |
| `ViewLeft: Double (read-only)` | `Double` |
| `ViewRight: Double (read-only)` | `Double` |
| `NewRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `ListRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `ScrollLeftRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `ScrollRightRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `LayoutWidth: Integer (read-only)` | `Integer` |
| `LayoutHeight: Integer (read-only)` | `Integer` |
| `LayoutScale: Double (read-only)` | `Double` |
| `Tabs: TsgcNavigationTabs` | [TsgcNavigationTabs](./TsgcNavigationTabs.md) |
| `ActiveIndex: Integer` | `Integer` |
| `TabMinWidth: Integer` | `Integer` |
| `TabMaxWidth: Integer` | `Integer` |
| `TabSizing: TsgcNavigationTabSizing` | [TsgcNavigationTabSizing](./TsgcNavigationTabSizing.md) |
| `ShowNewButton: Boolean` | `Boolean` |
| `ShowListButton: Boolean` | `Boolean` |
| `CloseButtons: TsgcNavigationTabCloseButtons` | [TsgcNavigationTabCloseButtons](./TsgcNavigationTabCloseButtons.md) |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` |
| `OnTabClose: TsgcNavigationTabCloseEvent` | [TsgcNavigationTabCloseEvent](./TsgcNavigationTabCloseEvent.md) |
| `OnTabMoved: TsgcNavigationTabMovedEvent` | [TsgcNavigationTabMovedEvent](./TsgcNavigationTabMovedEvent.md) |
| `OnNewTab: TNotifyEvent` | `TNotifyEvent` |
| `OnTabTearOff: TsgcNavigationTabTearOffEvent` | [TsgcNavigationTabTearOffEvent](./TsgcNavigationTabTearOffEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function GetNamePath: string;
procedure Layout(aWidth, aHeight: Integer; aScale: Double = 1; aCanvas: TsgcUICanvas = nil);
function HitTest(aX, aY: Double): TsgcNavigationTabHit;
function PinnedCount: Integer;
function VisibleCount: Integer;
function ActiveTab: TsgcNavigationTab;
function IsCloseVisible(aIndex: Integer): Boolean;
function IsTabSelectable(aIndex: Integer): Boolean;
function NextTab(aIndex: Integer; aWrap: Boolean = False): Integer;
function PrevTab(aIndex: Integer; aWrap: Boolean = False): Integer;
function SelectTab(aIndex: Integer): Boolean;
function CloseTab(aIndex: Integer): Boolean;
function MoveTab(aFrom, aTo: Integer): Boolean;
procedure NewTab;
procedure TearOff(aIndex: Integer; aX, aY: Double);
function EnsureVisible(aIndex: Integer): Boolean;
function ScrollBy(aSteps: Integer): Boolean;
function MaxScrollOffset: Double;
function InsertionX: Double;
procedure SetHot(aIndex: Integer; aKind: TsgcNavigationTabHitKind);
procedure SetPressed(aIndex: Integer; aKind: TsgcNavigationTabHitKind);
procedure SetDrag(aDragIndex, aInsertIndex: Integer);
function GetAccent: TsgcUIColor;
function SaveLayout: string;
function LoadLayout(const aJSON: string): Boolean;
```

