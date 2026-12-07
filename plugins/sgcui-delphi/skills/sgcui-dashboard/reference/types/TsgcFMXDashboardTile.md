# TsgcFMXDashboardTile

kind: class
unit: sgcDashboard_FMX

## Overview

**Unit:** sgcDashboard_FMX

**TsgcFMXDashboardTile** is one tile of a TsgcFMXDashboard, with the same members as TsgcVCLDashboardTile. A tile whose standard FMX **Locked** property is True never starts a runtime drag or resize.

### Data tiles

**TsgcFMXDashboardDataTile** descends from this class and is the base of the built-in tiles. It adds DataSource, CrossFilterSource, CrossFilterTarget, View, GetDesignProperties and SetDesignProperty. Descendants override DoCreateContent, DoBind, DoSaveSettings, DoLoadSettings, DoGetDesignProperties, DoSetDesignProperty and DoRaiseFilter, and register their class with sgcDashboardRegisterTileClass.

### Example

```pascal
constructor TfrmMain.Create(aOwner: TComponent);
var
  oTile: TsgcFMXDashboardTile;
  oCard: TsgcFMXKPICard;
begin
  inherited CreateNew(aOwner);
  Caption := 'sgcDashboard FMX Quick Start';
  Width := 900;
  Height := 560;

  FDashboard := TsgcFMXDashboard.Create(Self);
  FDashboard.Parent := Self;
  FDashboard.Align := TAlignLayout.Client;
  FDashboard.Columns := 12;
  FDashboard.RowHeight := 110;

  oTile := TsgcFMXDashboardTile.Create(Self);
  oTile.Parent := FDashboard;
  oTile.ColSpan := 4;
  oTile.RowSpan := 2;
  oTile.ShowHeader := False;

  oCard := TsgcFMXKPICard.Create(Self);
  oCard.Parent := oTile;
  oCard.Align := TAlignLayout.Client;
  oCard.Title := 'Active users';
  oCard.Value := '1,284';
  oCard.Trend := ktDown;
  oCard.TrendValue := '-2.1 %';
  oCard.AddValue(1310);
  oCard.AddValue(1284);

  FDashboard.Theme := utDark;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Dashboard: TsgcFMXDashboard (read-only)` | [TsgcFMXDashboard](./TsgcFMXDashboard.md) | The dashboard the tile belongs to, nil when its parent is not a dashboard. |
| `RuntimeCreated: Boolean (read-only)` | `Boolean` |  |
| `CompactCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](./TsgcDashboardTileCell.md) | The cell of the compact breakpoint class: Col, Row, ColSpan, RowSpan and Visible. ColSpan 0 (the default) scales the wide cell, Visible False hides the tile in that class. See Responsive Layout. |
| `MediumCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](./TsgcDashboardTileCell.md) | The cell of the medium breakpoint class, as CompactCell. |
| `Title: string` | `string` | Text of the tile header. |
| `ShowHeader: Boolean` | `Boolean` | Paints the header band with the Title. Default True. The client area of the tile starts below the header. |
| `ContentPadding: Integer` | `Integer` |  |
| `Col: Integer` | `Integer` | Zero based grid column of the tile. Default -1, placed by auto-flow. |
| `Row: Integer` | `Integer` | Zero based grid row of the tile. Default -1, placed by auto-flow. |
| `ColSpan: Integer` | `Integer` | Number of columns the tile covers. Default 3, clamped to 1 to Columns. |
| `RowSpan: Integer` | `Integer` | Number of rows the tile covers. Default 2, at least 1. |
| `ParentTheme: Boolean` | `Boolean` | The tile and its hosted controls follow the Theme of the dashboard. Default True. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | Theme of the tile. Setting it clears ParentTheme. Outside a dashboard a tile with ParentTheme uses utLight. |
| `Anchors: TAnchors` | `TAnchors` |  |
| `ClipChildren: Boolean` | `Boolean` |  |
| `ClipParent: Boolean` | `Boolean` |  |
| `Cursor: TCursor` | `TCursor` |  |
| `Enabled: Boolean` | `Boolean` |  |
| `Locked: Boolean` | `Boolean` | The standard FMX property. A locked tile is never moved or resized at runtime. Default False. |
| `Height` |  |  |
| `Hint: string` | `string` |  |
| `HitTest` |  |  |
| `Padding` |  |  |
| `Opacity` |  |  |
| `Margins` |  |  |
| `PopupMenu` |  |  |
| `Position` |  |  |
| `Size` |  |  |
| `Visible: Boolean` | `Boolean` |  |
| `Width` |  |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `ShowHint: Boolean` | `Boolean` |  |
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
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` |  |
| `OnPainting` |  |  |
| `OnPaint` |  |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | The tile was resized. |
| `OnResized` |  | The resize of the tile completed. |

## Methods

```pascal
function GetCell: TsgcDashboardCell;
procedure SetCell(const aCell: TsgcDashboardCell);
function GetBreakpointCell(aBreakpoint: TsgcDashboardBreakpoint): TsgcDashboardTileCell;
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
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

