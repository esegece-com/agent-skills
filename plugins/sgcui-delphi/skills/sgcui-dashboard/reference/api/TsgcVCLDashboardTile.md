# TsgcVCLDashboardTile

unit: sgcDashboard_VCL

Add `sgcDashboard_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `DesignTile: Boolean (read-only)` | `Boolean` | `__property bool DesignTile /* read-only */;` | Read only. True for a tile of the form (streamed or created in the IDE): LoadLayout and RemoveTile hide it instead of freeing it. |
| `Dashboard: TsgcVCLDashboard (read-only)` | [TsgcVCLDashboard](../types/TsgcVCLDashboard.md) | `__property TsgcVCLDashboard * Dashboard /* read-only */;` | The dashboard the tile belongs to, nil when its parent is not a dashboard. |
| `Title: string` | `string` | `__property UnicodeString Title;` | Text of the tile header. |
| `ShowHeader: Boolean` | `Boolean` | `__property bool ShowHeader;` | Paints the header band with the Title. Default True. The client area of the tile starts below the header. |
| `Col: Integer` | `Integer` | `__property int Col;` | Zero based grid column of the tile. Default -1, placed by auto-flow. |
| `Row: Integer` | `Integer` | `__property int Row;` | Zero based grid row of the tile. Default -1, placed by auto-flow. |
| `ColSpan: Integer` | `Integer` | `__property int ColSpan;` | Number of columns the tile covers. Default 3, clamped to 1 to Columns. |
| `RowSpan: Integer` | `Integer` | `__property int RowSpan;` | Number of rows the tile covers. Default 2, at least 1. |
| `CompactCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) | `__property TsgcDashboardTileCell * CompactCell;` | The cell of the compact breakpoint class: Col, Row, ColSpan, RowSpan and Visible. ColSpan 0 (the default) scales the wide cell, Visible False hides the tile in that class. See Responsive Layout. |
| `MediumCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) | `__property TsgcDashboardTileCell * MediumCell;` | The cell of the medium breakpoint class, as CompactCell. |
| `ParentTheme: Boolean` | `Boolean` | `__property bool ParentTheme;` | The tile and its hosted controls follow the Theme of the dashboard. Default True. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | Theme of the tile. Setting it clears ParentTheme. Outside a dashboard a tile with ParentTheme uses utLight. |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` | The tile is never moved or resized at runtime, even when the dashboard allows it. Default False. Not in the Community edition. |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` | The tile was resized, by an arrange of the dashboard or by a runtime resize. |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall SetBounds(int aLeft, int aTop, int aWidth, int aHeight);
TsgcDashboardCell __fastcall GetCell();
void __fastcall SetCell(const TsgcDashboardCell &aCell);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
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

