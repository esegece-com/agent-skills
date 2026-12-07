# TsgcVCLDashboardTile

kind: class
unit: sgcDashboard_VCL

## Overview

**Unit:** sgcDashboard_VCL

**TsgcVCLDashboardTile** is one tile of a TsgcVCLDashboard. It paints a themed card with a border, rounded corners and an optional header, and hosts any VCL control dropped into it: a chart, a map, a PDF viewer, a report preview, a KPI card or a standard control. The tile pushes its effective theme into the controls it hosts. The tile never draws the hosted controls itself.

### Data tiles

**TsgcVCLDashboardDataTile** descends from this class and is the base of the built-in tiles. It adds DataSource, CrossFilterSource, CrossFilterTarget, View, GetDesignProperties and SetDesignProperty. Descendants override DoCreateContent, DoBind, DoSaveSettings, DoLoadSettings, DoGetDesignProperties, DoSetDesignProperty and DoRaiseFilter, and register their class with sgcDashboardRegisterTileClass.

### Example

Tiles follow the dashboard theme unless they set their own:

```pascal
procedure ApplyThemes(aDashboard: TsgcVCLDashboard;
  aTileLight: TsgcVCLDashboardTile);
begin
  // every tile with ParentTheme = True follows the dashboard
  aDashboard.Theme := utDark;
  // this tile keeps its own theme: setting Theme clears ParentTheme
  aTileLight.Theme := utLight;
  // back to the dashboard theme
  aTileLight.ParentTheme := True;
  // pushes the theme again, after controls were changed in code
  aDashboard.ApplyTheme;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `DesignTile: Boolean (read-only)` | `Boolean` | Read only. True for a tile of the form (streamed or created in the IDE): LoadLayout and RemoveTile hide it instead of freeing it. |
| `Dashboard: TsgcVCLDashboard (read-only)` | [TsgcVCLDashboard](./TsgcVCLDashboard.md) | The dashboard the tile belongs to, nil when its parent is not a dashboard. |
| `Title: string` | `string` | Text of the tile header. |
| `ShowHeader: Boolean` | `Boolean` | Paints the header band with the Title. Default True. The client area of the tile starts below the header. |
| `Col: Integer` | `Integer` | Zero based grid column of the tile. Default -1, placed by auto-flow. |
| `Row: Integer` | `Integer` | Zero based grid row of the tile. Default -1, placed by auto-flow. |
| `ColSpan: Integer` | `Integer` | Number of columns the tile covers. Default 3, clamped to 1 to Columns. |
| `RowSpan: Integer` | `Integer` | Number of rows the tile covers. Default 2, at least 1. |
| `CompactCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](./TsgcDashboardTileCell.md) | The cell of the compact breakpoint class: Col, Row, ColSpan, RowSpan and Visible. ColSpan 0 (the default) scales the wide cell, Visible False hides the tile in that class. See Responsive Layout. |
| `MediumCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](./TsgcDashboardTileCell.md) | The cell of the medium breakpoint class, as CompactCell. |
| `ParentTheme: Boolean` | `Boolean` | The tile and its hosted controls follow the Theme of the dashboard. Default True. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | Theme of the tile. Setting it clears ParentTheme. Outside a dashboard a tile with ParentTheme uses utLight. |
| `Locked: Boolean` | `Boolean` | The tile is never moved or resized at runtime, even when the dashboard allows it. Default False. Not in the Community edition. |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |  |
| `Enabled: Boolean` | `Boolean` |  |
| `Hint: string` | `string` |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `PopupMenu` |  |  |
| `ShowHint: Boolean` | `Boolean` |  |
| `Visible: Boolean` | `Boolean` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `MaxFPS: Integer` | `Integer` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |  |
| `ParentBiDiMode: Boolean` | `Boolean` |  |
| `AccessibleName: string` | `string` |  |
| `AccessibleDescription: string` | `string` |  |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |  |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | The tile was resized, by an arrange of the dashboard or by a runtime resize. |

## Methods

```pascal
procedure SetBounds(aLeft, aTop, aWidth, aHeight: Integer);
function GetCell: TsgcDashboardCell;
procedure SetCell(const aCell: TsgcDashboardCell);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

| Methods | Description |
| --- | --- |
| `GetCell` | The requested cell of the tile, a record with Col, Row, ColSpan and RowSpan. |
| `SetCell` | Sets Col, Row, ColSpan and RowSpan at once, with a single arrange of the dashboard. |

## Method details

### GetCell

The requested cell of the tile, a record with Col, Row, ColSpan and RowSpan.

```pascal
function GetCell: TsgcDashboardCell;
```

```cpp
TsgcDashboardCell __fastcall GetCell();
```

**Returns:** TsgcDashboardCell

### SetCell

Sets Col, Row, ColSpan and RowSpan at once, with a single arrange of the dashboard.

```pascal
procedure SetCell(const aCell: TsgcDashboardCell);
```

```cpp
void __fastcall SetCell(const TsgcDashboardCell &aCell);
```

