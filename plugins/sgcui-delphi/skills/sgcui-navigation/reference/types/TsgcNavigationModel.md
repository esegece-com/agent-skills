# TsgcNavigationModel

kind: class
unit: sgcNavigation_Model

## Properties

| Delphi | Type |
| --- | --- |
| `CommandSource: IsgcUICommandSource (read-only)` | [IsgcUICommandSource](./IsgcUICommandSource.md) |
| `ShowFocus: Boolean` | `Boolean` |
| `HotIndex: Integer` | `Integer` |
| `PressedIndex: Integer` | `Integer` |
| `FocusedIndex: Integer` | `Integer` |
| `LayoutScale: Double (read-only)` | `Double` |
| `LayoutWidth: Integer (read-only)` | `Integer` |
| `Items: TsgcNavigationItems` | [TsgcNavigationItems](./TsgcNavigationItems.md) |
| `Mode: TsgcNavigationMode` | [TsgcNavigationMode](./TsgcNavigationMode.md) |
| `Collapsed: Boolean` | `Boolean` |
| `ShowMenuButton: Boolean` | `Boolean` |
| `ExpandedWidth: Integer` | `Integer` |
| `CollapsedWidth: Integer` | `Integer` |
| `ItemHeight: Integer` | `Integer` |
| `GroupHeight: Integer` | `Integer` |
| `Indent: Integer` | `Integer` |
| `AllowMultiExpand: Boolean` | `Boolean` |
| `SelectedIndex: Integer` | `Integer` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `Filter: string` | `string` |
| `FilterMode: TsgcNavigationFilterMode` | [TsgcNavigationFilterMode](./TsgcNavigationFilterMode.md) |
| `ShowSearch: Boolean` | `Boolean` |
| `SearchPlaceholder: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnActivateItem: TsgcNavigationActivateEvent` | [TsgcNavigationActivateEvent](./TsgcNavigationActivateEvent.md) |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function GetNamePath: string;
function GroupOf(aIndex: Integer): Integer;
function IsItemShown(aIndex: Integer): Boolean;
function IsItemFocusable(aIndex: Integer): Boolean;
procedure Layout(aWidth: Integer; aScale: Double = 1; aHeight: Double = 0; aScrollY: Double = 0);
function ContentHeight: Double;
function FooterRect: TsgcUIRect;
function IsFooterItem(aIndex: Integer): Boolean;
function HitTest(aX, aY: Double; out aPart: TsgcNavigationPart): Integer;
function HitTest(aX, aY: Double): Integer;
function NextVisible(aIndex: Integer): Integer;
function PrevVisible(aIndex: Integer): Integer;
procedure ToggleGroup(aIndex: Integer);
function ParentOf(aIndex: Integer): Integer;
function HasChildren(aIndex: Integer): Boolean;
function IsItemExpanded(aIndex: Integer): Boolean;
procedure ExpandAll;
procedure CollapseAll;
procedure Expand(aIndex: Integer; aRecursive: Boolean = False);
procedure Collapse(aIndex: Integer);
function ItemPath(aIndex: Integer): string;
function MatchPositions(aIndex: Integer): TsgcFuzzyPositions;
function SearchRect: TsgcUIRect;
function MenuRect: TsgcUIRect;
procedure ActivateItem(aIndex: Integer; aPart: TsgcNavigationPart = npItem);
procedure DefaultActivateItem(aIndex: Integer; aPart: TsgcNavigationPart = npItem; aComponent: TComponent = nil);
function HandleKey(aKey: TsgcNavigationKey; aShift: TShiftState; aRightToLeft: Boolean): Boolean;
function HandleChar(aChar: Char): Boolean;
procedure ResetTypeAhead;
function CurrentWidth: Integer;
function GetAccent: TsgcUIColor;
```

