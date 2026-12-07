# TsgcFMXDashboardTileLauncher

unit: sgcDashboard_TileLauncher_FMX

Add `sgcDashboard_TileLauncher_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboard_TileLauncher_FMX

**TsgcFMXDashboardTileLauncher** is the FireMonkey tile launcher, available from Delphi XE6 (SGC_DASHBOARD_FMX) on Windows, macOS, iOS, Android and Linux with FMXLinux. It has the same members as TsgcVCLDashboardTileLauncher and paints the same TsgcDashboardTileLauncher model. The **Images** property needs Delphi XE8 or later. Coordinates are logical control coordinates; the control converts them to the device pixels of the model with the input scale.

### Keyboard

The arrow keys move the focus to the nearest enabled tile in that direction, across groups, mirrored in right to left mode. Home and End go to the first and the last tile, and Enter or Space raise OnTileClick. The mouse wheel scrolls, the thumb of the overlay scroll bar can be dragged and a click on its track pages.

### Accessibility

Screen readers see the launcher as a list of tiles, each a list item with the invoke pattern.

### Example

A vertical launcher with a large tile and a small tile with a badge:

```pascal
procedure FillLauncher(aLauncher: TsgcFMXDashboardTileLauncher);
var
  oTile: TsgcDashboardTileLauncherTile;
begin
  aLauncher.BeginUpdate;
  try
    aLauncher.Orientation := dtoVertical;
    aLauncher.GroupColumns := 8;
    aLauncher.Groups.Add.Caption := 'Work';
    oTile := aLauncher.Tiles.Add;
    oTile.Caption := 'Reports';
    oTile.Size := dtsLarge;
    oTile := aLauncher.Tiles.Add;
    oTile.Caption := 'Notes';
    oTile.Size := dtsSmall;
    oTile.Badge := 'New';
  finally
    aLauncher.EndUpdate;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Launcher: TsgcDashboardTileLauncher (read-only)` | [TsgcDashboardTileLauncher](../types/TsgcDashboardTileLauncher.md) | `__property TsgcDashboardTileLauncher * Launcher /* read-only */;` | The launcher model, also usable for headless PNG output. |
| `FocusedTile: TsgcDashboardTileLauncherTile` | [TsgcDashboardTileLauncherTile](../types/TsgcDashboardTileLauncherTile.md) | `__property TsgcDashboardTileLauncherTile * FocusedTile;` | The tile with the keyboard focus, nil when none. |
| `Groups: TsgcDashboardTileLauncherGroups` | [TsgcDashboardTileLauncherGroups](../types/TsgcDashboardTileLauncherGroups.md) | `__property TsgcDashboardTileLauncherGroups * Groups;` | The groups: Caption and Visible, see Groups. |
| `Tiles: TsgcDashboardTileLauncherTiles` | [TsgcDashboardTileLauncherTiles](../types/TsgcDashboardTileLauncherTiles.md) | `__property TsgcDashboardTileLauncherTiles * Tiles;` | The tiles: Caption, Subtitle, GroupIndex, Size, Color, ImageIndex, Badge, Enabled, Visible, Hint and Tag, see Tiles. |
| `Orientation: TsgcDashboardTileLauncherOrientation` | [TsgcDashboardTileLauncherOrientation](../types/TsgcDashboardTileLauncherOrientation.md) | `__property TsgcDashboardTileLauncherOrientation Orientation;` | dtoHorizontal (default): groups side by side, horizontal scroll. dtoVertical: groups stacked, vertical scroll. |
| `CellSize: Integer` | `Integer` | `__property int CellSize;` | Size of one cell. Default 48. |
| `Spacing: Integer` | `Integer` | `__property int Spacing;` | Space between two cells. Default 4. |
| `GroupColumns: Integer` | `Integer` | `__property int GroupColumns;` | Number of cells in one row of a group. Default 6. |
| `GroupSpacing: Integer` | `Integer` | `__property int GroupSpacing;` | Space between two groups. Default 32. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight or utDark. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | The FMX image list of the ImageIndex of the tiles. Delphi XE8 or later. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |  |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |  |
| `Height` |  | `__property Height;` |  |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Padding` |  | `__property Padding;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Margins` |  | `__property Margins;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `RotationAngle` |  | `__property RotationAngle;` |  |
| `RotationCenter` |  | `__property RotationCenter;` |  |
| `Scale` |  | `__property Scale;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` | Default True, so the launcher takes the keyboard focus with Tab. |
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
| `OnTileClick: TsgcDashboardTileLauncherTileEvent` | [TsgcDashboardTileLauncherTileEvent](../types/TsgcDashboardTileLauncherTileEvent.md) | `__property TsgcDashboardTileLauncherTileEvent OnTileClick;` | procedure(Sender: TObject; Tile: TsgcDashboardTileLauncherTile). An enabled tile was clicked, or Enter or Space was pressed on the focused tile. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |

## Methods

Delphi

```pascal
procedure BeginUpdate;
procedure EndUpdate;
function TileAt(X, Y: Single): TsgcDashboardTileLauncherTile;
function TileRect(Tile: TsgcDashboardTileLauncherTile): TRectF;
procedure ScrollToTile(Tile: TsgcDashboardTileLauncherTile);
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
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
TsgcDashboardTileLauncherTile * __fastcall TileAt(float X, float Y);
TRectF __fastcall TileRect(TsgcDashboardTileLauncherTile * Tile);
void __fastcall ScrollToTile(TsgcDashboardTileLauncherTile * Tile);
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
| `BeginUpdate` | Batch changes: one layout and one repaint at the last EndUpdate. |
| `EndUpdate` | Batch changes: one layout and one repaint at the last EndUpdate. |
| `TileAt` | The tile at a point in logical control coordinates, nil when none. |
| `TileRect` | The rectangle of a tile in logical control coordinates. |
| `ScrollToTile` | Scrolls the least amount that shows the whole tile. |

## Method details

### BeginUpdate

Batch changes: one layout and one repaint at the last EndUpdate.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Batch changes: one layout and one repaint at the last EndUpdate.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### TileAt

The tile at a point in logical control coordinates, nil when none.

```pascal
function TileAt(X, Y: Single): TsgcDashboardTileLauncherTile;
```

```cpp
TsgcDashboardTileLauncherTile * __fastcall TileAt(float X, float Y);
```

**Returns:** TsgcDashboardTileLauncherTile

### TileRect

The rectangle of a tile in logical control coordinates.

```pascal
function TileRect(Tile: TsgcDashboardTileLauncherTile): TRectF;
```

```cpp
TRectF __fastcall TileRect(TsgcDashboardTileLauncherTile * Tile);
```

**Returns:** TRectF

### ScrollToTile

Scrolls the least amount that shows the whole tile.

```pascal
procedure ScrollToTile(Tile: TsgcDashboardTileLauncherTile);
```

```cpp
void __fastcall ScrollToTile(TsgcDashboardTileLauncherTile * Tile);
```

