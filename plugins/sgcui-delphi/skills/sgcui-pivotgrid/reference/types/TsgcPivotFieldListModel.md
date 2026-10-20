# TsgcPivotFieldListModel

kind: class
unit: sgcPivotGrid_FieldList

## Properties

| Delphi | Type |
| --- | --- |
| `Engine: TsgcPivotEngine` | [TsgcPivotEngine](./TsgcPivotEngine.md) |
| `Fields: TsgcPivotFields (read-only)` | [TsgcPivotFields](./TsgcPivotFields.md) |
| `Pending: Boolean (read-only)` | `Boolean` |
| `Width: Double (read-only)` | `Double` |
| `Height: Double (read-only)` | `Double` |
| `ListScroll: Double` | `Double` |
| `Hot: TsgcPivotFieldListHitInfo (read-only)` | [TsgcPivotFieldListHitInfo](./TsgcPivotFieldListHitInfo.md) |
| `DragState: TsgcPivotFieldListDragState (read-only)` | [TsgcPivotFieldListDragState](./TsgcPivotFieldListDragState.md) |
| `DragSource: TsgcPivotFieldListHitInfo (read-only)` | [TsgcPivotFieldListHitInfo](./TsgcPivotFieldListHitInfo.md) |
| `DragX: Double (read-only)` | `Double` |
| `DragY: Double (read-only)` | `Double` |
| `DropAction: TsgcPivotFieldListDropAction (read-only)` | [TsgcPivotFieldListDropAction](./TsgcPivotFieldListDropAction.md) |
| `DropArea: TsgcPivotArea (read-only)` | [TsgcPivotArea](./TsgcPivotArea.md) |
| `DropIndex: Integer (read-only)` | `Integer` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `FontSize: Double` | `Double` |
| `ShowFilterArea: Boolean` | `Boolean` |
| `DeferUpdate: Boolean` | `Boolean` |
| `Layout: TsgcPivotFieldListLayout` | [TsgcPivotFieldListLayout](./TsgcPivotFieldListLayout.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnBeforeFieldMove: TsgcPivotBeforeFieldMoveEvent` | [TsgcPivotBeforeFieldMoveEvent](./TsgcPivotBeforeFieldMoveEvent.md) |
| `OnFieldMoved: TsgcPivotFieldMovedEvent` | [TsgcPivotFieldMovedEvent](./TsgcPivotFieldMovedEvent.md) |

## Methods

```pascal
procedure SetSize(aWidth, aHeight: Double);
function Colors: TsgcUIThemeColors;
function ListCount: Integer;
function ListItemName(aIndex: Integer): string;
function ListRect: TsgcUIRect;
function ListItemRect(aIndex: Integer): TsgcUIRect;
function ListContentHeight: Double;
function IsColumnUsed(const aName: string): Boolean;
function ZoneVisible(aArea: TsgcPivotArea): Boolean;
function ZoneRect(aArea: TsgcPivotArea): TsgcUIRect;
function ZoneCaption(aArea: TsgcPivotArea): string;
function ChipCount(aArea: TsgcPivotArea): Integer;
function ChipRect(aArea: TsgcPivotArea; aIndex: Integer): TsgcUIRect;
function ChipButtonRect(aArea: TsgcPivotArea; aIndex: Integer): TsgcUIRect;
function HitTest(aX, aY: Double): TsgcPivotFieldListHitInfo;
function MouseDown(aX, aY: Double): Boolean;
procedure MouseMove(aX, aY: Double);
function MouseUp(aX, aY: Double): Boolean;
procedure MouseLeave;
procedure CancelDrag;
procedure SetFieldAggregation(aField: TsgcPivotField; aAggregation: TsgcPivotAggregation);
procedure SetFieldFilter(aField: TsgcPivotField; aValues: TStrings; aExclude: Boolean);
procedure ApplyChanges;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
function ContentHeight(aWidth: Double): Double;
function ExpandField(aField: TsgcPivotField; aExpand: Boolean): Boolean;
function RemoveField(aField: TsgcPivotField): Boolean;
```

