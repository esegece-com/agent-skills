# TsgcDashboardLayout

kind: class
unit: sgcDashboard_Layout

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Keys[Index: Integer]: Pointer (read-only)` | `Pointer` |
| `Cell[Index: Integer]: TsgcDashboardCell (read-only)` | [TsgcDashboardCell](./TsgcDashboardCell.md) |
| `PlacedCell[Index: Integer]: TsgcDashboardCell (read-only)` | [TsgcDashboardCell](./TsgcDashboardCell.md) |
| `Rect[Index: Integer]: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `Columns: Integer` | `Integer` |
| `RowHeight: Integer` | `Integer` |
| `Gap: Integer` | `Integer` |
| `Padding: Integer` | `Integer` |
| `AutoFlow: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function AddItem(aKey: Pointer; const aCell: TsgcDashboardCell): Integer;
function UpdateItem(aKey: Pointer; const aCell: TsgcDashboardCell): Boolean;
function RemoveItem(aKey: Pointer): Boolean;
function IndexOf(aKey: Pointer): Integer;
procedure Clear;
procedure Arrange(aWidth: Double; aScale: Double);
function ContentHeight(aScale: Double): Double;
function HitTest(X, Y: Double): Integer;
function CellFromPoint(X, Y, aWidth, aScale: Double): TsgcDashboardCell;
function SnapMove(Index: Integer; dX, dY, aWidth, aScale: Double) : TsgcDashboardCell;
function SnapResize(Index: Integer; dW, dH, aWidth, aScale: Double) : TsgcDashboardCell;
```

