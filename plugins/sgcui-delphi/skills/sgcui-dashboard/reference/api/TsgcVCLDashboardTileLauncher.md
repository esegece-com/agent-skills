# TsgcVCLDashboardTileLauncher

unit: sgcDashboard_TileLauncher_VCL

Add `sgcDashboard_TileLauncher_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboard_TileLauncher_VCL

**TsgcVCLDashboardTileLauncher** is the VCL tile launcher, Windows only: a start menu style screen of tiles of four sizes in captioned groups, with scrolling, keyboard navigation and the light and dark themes. The control owns a TsgcDashboardTileLauncher, publishes its properties and paints it through the sgcUICore VCL control base. It is part of every edition and is used from C++Builder the same way.

Hover highlights a tile, a press sinks it and a click raises **OnTileClick**. The mouse wheel scrolls, in the horizontal orientation too, the thumb of the overlay scroll bar can be dragged and a click on its track pages. The tooltip is the **Hint** of the tile under the mouse, and the **ImageIndex** of a tile is drawn from **Images**.

### Keyboard

| Key | Action |
| --- | --- |
| Left, Right, Up, Down | Moves the focus to the nearest enabled tile in that direction, across groups. Left and Right are mirrored in right to left mode. |
| Home, End | Moves the focus to the first or the last tile. |
| Enter, Space | Raises OnTileClick for the focused tile. |

The focused tile is scrolled into view and drawn with the focus ring of the theme.

### Accessibility

Screen readers see the launcher as a list. Every shown tile is a list item, in layout order, with its Caption as name and its Hint as help text, and the invoke pattern raises OnTileClick.

### Example

A launcher with two groups, a wide tile with a badge, a disabled tile and a click handler:

```pascal
procedure TForm1.BuildLauncher;
var
  oTile: TsgcDashboardTileLauncherTile;
begin
  Launcher := TsgcVCLDashboardTileLauncher.Create(Self);
  Launcher.Parent := Self;
  Launcher.Align := alClient;
  Launcher.Theme := utDark;
  Launcher.OnTileClick := LauncherTileClick;
  Launcher.BeginUpdate;
  try
    Launcher.Groups.Add.Caption := 'Communication';
    Launcher.Groups.Add.Caption := 'Tools';

    oTile := Launcher.Tiles.Add;
    oTile.Caption := 'Mail';
    oTile.Subtitle := '4 unread';
    oTile.Badge := '4';
    oTile.Size := dtsWide;
    oTile.GroupIndex := 0;

    oTile := Launcher.Tiles.Add;
    oTile.Caption := 'Calendar';
    oTile.Size := dtsMedium;
    oTile.GroupIndex := 0;

    oTile := Launcher.Tiles.Add;
    oTile.Caption := 'Settings';
    oTile.Size := dtsSmall;
    oTile.GroupIndex := 1;
    // $AARRGGBB, 0 takes the theme palette
    oTile.Color := $FF107C10;

    oTile := Launcher.Tiles.Add;
    oTile.Caption := 'Backup';
    oTile.Size := dtsSmall;
    oTile.GroupIndex := 1;
    oTile.Enabled := False;
  finally
    Launcher.EndUpdate;
  end;
end;

procedure TForm1.LauncherTileClick(Sender: TObject;
  Tile: TsgcDashboardTileLauncherTile);
begin
  Caption := 'Open ' + Tile.Caption;
end;
```

Scrolling a tile into view and giving it the keyboard focus:

```pascal
procedure TForm1.ShowMailTile;
var
  oTile: TsgcDashboardTileLauncherTile;
begin
  oTile := Launcher.Tiles[0];
  Launcher.ScrollToTile(oTile);
  Launcher.FocusedTile := oTile;
  Launcher.SetFocus;
end;
```

The same launcher in C++Builder:

```cpp
#include "sgcDashboard_TileLauncher_VCL.hpp"

void TForm1::BuildLauncher()
{
  Launcher = new TsgcVCLDashboardTileLauncher(this);
  Launcher->Parent = this;
  Launcher->Align = alClient;
  Launcher->OnTileClick = LauncherTileClick;
  Launcher->BeginUpdate();
  try
  {
    Launcher->Groups->Add()->Caption = "Communication";
    Launcher->Groups->Add()->Caption = "Tools";

    TsgcDashboardTileLauncherTile *oTile = Launcher->Tiles->Add();
    oTile->Caption = "Mail";
    oTile->Subtitle = "4 unread";
    oTile->Badge = "4";
    oTile->Size = dtsWide;
    oTile->GroupIndex = 0;

    oTile = Launcher->Tiles->Add();
    oTile->Caption = "Settings";
    oTile->Size = dtsSmall;
    oTile->GroupIndex = 1;
  }
  __finally
  {
    Launcher->EndUpdate();
  }
}

void __fastcall TForm1::LauncherTileClick(TObject *Sender,
  TsgcDashboardTileLauncherTile *Tile)
{
  Caption = "Open " + Tile->Caption;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Launcher: TsgcDashboardTileLauncher (read-only)` | [TsgcDashboardTileLauncher](../types/TsgcDashboardTileLauncher.md) | `__property TsgcDashboardTileLauncher * Launcher /* read-only */;` | The launcher model, also usable for headless PNG output. |
| `FocusedTile: TsgcDashboardTileLauncherTile` | [TsgcDashboardTileLauncherTile](../types/TsgcDashboardTileLauncherTile.md) | `__property TsgcDashboardTileLauncherTile * FocusedTile;` | The tile with the keyboard focus, nil when none. |
| `Groups: TsgcDashboardTileLauncherGroups` | [TsgcDashboardTileLauncherGroups](../types/TsgcDashboardTileLauncherGroups.md) | `__property TsgcDashboardTileLauncherGroups * Groups;` | The groups: Caption and Visible, see Groups. |
| `Tiles: TsgcDashboardTileLauncherTiles` | [TsgcDashboardTileLauncherTiles](../types/TsgcDashboardTileLauncherTiles.md) | `__property TsgcDashboardTileLauncherTiles * Tiles;` | The tiles: Caption, Subtitle, GroupIndex, Size, Color, ImageIndex, Badge, Enabled, Visible, Hint and Tag, see Tiles. |
| `Orientation: TsgcDashboardTileLauncherOrientation` | [TsgcDashboardTileLauncherOrientation](../types/TsgcDashboardTileLauncherOrientation.md) | `__property TsgcDashboardTileLauncherOrientation Orientation;` | dtoHorizontal (default): groups side by side, horizontal scroll. dtoVertical: groups stacked, vertical scroll. |
| `CellSize: Integer` | `Integer` | `__property int CellSize;` | Size of one cell at 96 dpi. Default 48. A dtsSmall tile is 1 x 1 cells, dtsMedium 2 x 2, dtsWide 4 x 2 and dtsLarge 4 x 4. |
| `Spacing: Integer` | `Integer` | `__property int Spacing;` | Space between two cells at 96 dpi. Default 4. |
| `GroupColumns: Integer` | `Integer` | `__property int GroupColumns;` | Number of cells in one row of a group. Default 6. |
| `GroupSpacing: Integer` | `Integer` | `__property int GroupSpacing;` | Space between two groups at 96 dpi. Default 32. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight or utDark. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | The image list of the ImageIndex of the tiles. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` | Default True, so the launcher takes the keyboard focus with Tab. |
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
| `OnTileClick: TsgcDashboardTileLauncherTileEvent` | [TsgcDashboardTileLauncherTileEvent](../types/TsgcDashboardTileLauncherTileEvent.md) | `__property TsgcDashboardTileLauncherTileEvent OnTileClick;` | procedure(Sender: TObject; Tile: TsgcDashboardTileLauncherTile). An enabled tile was clicked, or Enter or Space was pressed on the focused tile. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |

## Methods

Delphi

```pascal
procedure BeginUpdate;
procedure EndUpdate;
function TileAt(X, Y: Integer): TsgcDashboardTileLauncherTile;
function TileRect(Tile: TsgcDashboardTileLauncherTile): TRect;
procedure ScrollToTile(Tile: TsgcDashboardTileLauncherTile);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
TsgcDashboardTileLauncherTile * __fastcall TileAt(int X, int Y);
TRect __fastcall TileRect(TsgcDashboardTileLauncherTile * Tile);
void __fastcall ScrollToTile(TsgcDashboardTileLauncherTile * Tile);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `BeginUpdate` | Batch changes: one layout and one repaint at the last EndUpdate. |
| `EndUpdate` | Batch changes: one layout and one repaint at the last EndUpdate. |
| `TileAt` | The tile at a point in client coordinates, nil when none. |
| `TileRect` | The rectangle of a tile in client coordinates, with the scroll offset applied. |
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

The tile at a point in client coordinates, nil when none.

```pascal
function TileAt(X, Y: Integer): TsgcDashboardTileLauncherTile;
```

```cpp
TsgcDashboardTileLauncherTile * __fastcall TileAt(int X, int Y);
```

**Returns:** TsgcDashboardTileLauncherTile

### TileRect

The rectangle of a tile in client coordinates, with the scroll offset applied.

```pascal
function TileRect(Tile: TsgcDashboardTileLauncherTile): TRect;
```

```cpp
TRect __fastcall TileRect(TsgcDashboardTileLauncherTile * Tile);
```

**Returns:** TRect

### ScrollToTile

Scrolls the least amount that shows the whole tile.

```pascal
procedure ScrollToTile(Tile: TsgcDashboardTileLauncherTile);
```

```cpp
void __fastcall ScrollToTile(TsgcDashboardTileLauncherTile * Tile);
```

