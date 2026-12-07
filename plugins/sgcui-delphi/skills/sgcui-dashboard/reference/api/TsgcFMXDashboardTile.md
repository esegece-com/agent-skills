# TsgcFMXDashboardTile

unit: sgcDashboard_FMX

Add `sgcDashboard_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Dashboard: TsgcFMXDashboard (read-only)` | [TsgcFMXDashboard](../types/TsgcFMXDashboard.md) | `__property TsgcFMXDashboard * Dashboard /* read-only */;` | The dashboard the tile belongs to, nil when its parent is not a dashboard. |
| `RuntimeCreated: Boolean (read-only)` | `Boolean` | `__property bool RuntimeCreated /* read-only */;` |  |
| `CompactCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) | `__property TsgcDashboardTileCell * CompactCell;` | The cell of the compact breakpoint class: Col, Row, ColSpan, RowSpan and Visible. ColSpan 0 (the default) scales the wide cell, Visible False hides the tile in that class. See Responsive Layout. |
| `MediumCell: TsgcDashboardTileCell` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) | `__property TsgcDashboardTileCell * MediumCell;` | The cell of the medium breakpoint class, as CompactCell. |
| `Title: string` | `string` | `__property UnicodeString Title;` | Text of the tile header. |
| `ShowHeader: Boolean` | `Boolean` | `__property bool ShowHeader;` | Paints the header band with the Title. Default True. The client area of the tile starts below the header. |
| `ContentPadding: Integer` | `Integer` | `__property int ContentPadding;` |  |
| `Col: Integer` | `Integer` | `__property int Col;` | Zero based grid column of the tile. Default -1, placed by auto-flow. |
| `Row: Integer` | `Integer` | `__property int Row;` | Zero based grid row of the tile. Default -1, placed by auto-flow. |
| `ColSpan: Integer` | `Integer` | `__property int ColSpan;` | Number of columns the tile covers. Default 3, clamped to 1 to Columns. |
| `RowSpan: Integer` | `Integer` | `__property int RowSpan;` | Number of rows the tile covers. Default 2, at least 1. |
| `ParentTheme: Boolean` | `Boolean` | `__property bool ParentTheme;` | The tile and its hosted controls follow the Theme of the dashboard. Default True. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | Theme of the tile. Setting it clears ParentTheme. Outside a dashboard a tile with ParentTheme uses utLight. |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |  |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` | The standard FMX property. A locked tile is never moved or resized at runtime. Default False. |
| `Height` |  | `__property Height;` |  |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Padding` |  | `__property Padding;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Margins` |  | `__property Margins;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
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
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |  |
| `OnPainting` |  | `__property OnPainting;` |  |
| `OnPaint` |  | `__property OnPaint;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` | The tile was resized. |
| `OnResized` |  | `__property OnResized;` | The resize of the tile completed. |

## Methods

Delphi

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

C++Builder

```cpp
TsgcDashboardCell __fastcall GetCell();
void __fastcall SetCell(const TsgcDashboardCell &aCell);
TsgcDashboardTileCell * __fastcall GetBreakpointCell(TsgcDashboardBreakpoint aBreakpoint);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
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

