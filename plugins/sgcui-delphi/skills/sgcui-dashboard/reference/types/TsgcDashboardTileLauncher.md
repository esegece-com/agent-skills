# TsgcDashboardTileLauncher

kind: class
unit: sgcDashboard_TileLauncher

## Overview

**Unit:** sgcDashboard_TileLauncher

**TsgcDashboardTileLauncher** is the framework neutral model, layout and renderer of the tile launcher, a start menu style screen of tiles in captioned groups. It is a TPersistent with no dependency on VCL or FireMonkey. TsgcVCLDashboardTileLauncher and TsgcFMXDashboardTileLauncher own one model, publish its properties and paint it, and the same model renders a headless PNG with **SaveToPNG**. The tile launcher is part of every edition, Community included.

### Layout

Each visible group is a grid **GroupColumns** cells wide, with its caption above it. A tile covers a number of cells given by its **Size**:

| Size | Cells (columns x rows) |
| --- | --- |
| dtsSmall | 1 x 1 |
| dtsMedium (default) | 2 x 2 |
| dtsWide | 4 x 2 |
| dtsLarge | 4 x 4 |

Tiles are packed first fit in reading order: a tile goes to the first row and column where its cells are free, so a hole left by a large tile is filled by the small tiles that follow it. With **Orientation** dtoHorizontal the groups are placed side by side and the launcher scrolls horizontally; with dtoVertical they are stacked and it scrolls vertically. A tile whose **GroupIndex** is -1 or out of range belongs to the first group. With no groups at all, every tile is in one group without a caption. **CellSize**, **Spacing** and **GroupSpacing** are 96 dpi pixels multiplied by **Scale**; the coordinates of the public methods are device pixels of the view, with the scroll offset applied. A themed overlay scroll bar is drawn when the content does not fit.

### Groups

**Groups.Add** returns a new **TsgcDashboardTileLauncherGroup**:

| Property | Type | Description |
| --- | --- | --- |
| Caption | string | The caption drawn above the group. |
| Visible | Boolean | Default True. A hidden group hides its tiles. |

### Tiles

**Tiles.Add** returns a new **TsgcDashboardTileLauncherTile**:

| Property | Type | Description |
| --- | --- | --- |
| Caption | string | The text of the tile. |
| Subtitle | string | A second, smaller line of text. |
| GroupIndex | Integer | The index of the group of the tile. Default -1; -1 or out of range is the first group. |
| Size | TsgcDashboardTileSize | dtsSmall, dtsMedium (default), dtsWide or dtsLarge, see Layout. |
| Color | TsgcUIColor | $AARRGGBB fill of the tile. 0 (default) takes the accent palette of the theme, rotating by the tile index like the dashboard tiles. |
| ImageIndex | Integer | The image drawn from the Images of the control. Default -1, no image. |
| Badge | string | Drawn top right as a pill when not empty, for example '4' or 'New'. |
| Enabled | Boolean | Default True. A disabled tile is drawn dimmed, cannot be clicked and is skipped by the keyboard. |
| Visible | Boolean | Default True. A hidden tile takes no cells. |
| Hint | string | The tooltip of the tile in the controls and the help text read by screen readers. |
| Tag | Integer | Free for the application. Default 0. |

### Accessibility

The controls expose the launcher to screen readers as a list: every shown tile is a list item, in layout order, with its Caption as name, its Hint as help text and the invoke pattern, which raises OnTileClick. The provider class is **TsgcDashboardTileLauncherAccProvider**.

### Example

A headless PNG of a launcher, with no form:

```pascal
procedure SaveLauncherImage(const aFileName: string);
var
  oLauncher: TsgcDashboardTileLauncher;
  oTile: TsgcDashboardTileLauncherTile;
begin
  oLauncher := TsgcDashboardTileLauncher.Create;
  try
    oLauncher.Theme := utLight;
    oLauncher.Groups.Add.Caption := 'Apps';
    oTile := oLauncher.Tiles.Add;
    oTile.Caption := 'Sales';
    oTile.Size := dtsWide;
    oTile := oLauncher.Tiles.Add;
    oTile.Caption := 'Stock';
    oTile.Badge := '12';
    oLauncher.SaveToPNG(aFileName, 480, 300, 2);
  finally
    oLauncher.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `OrderCount: Integer (read-only)` | `Integer` | The tiles shown, in layout order: group by group, in packing order. |
| `OrderTiles[Index: Integer]: TsgcDashboardTileLauncherTile (read-only)` | [TsgcDashboardTileLauncherTile](./TsgcDashboardTileLauncherTile.md) | The tiles shown, in layout order: group by group, in packing order. |
| `Scale: Double` | `Double` | The HiDPI factor applied to every size. Render sets it. |
| `Width: Double (read-only)` | `Double` | The view size in device pixels, set with SetSize or Render. |
| `Height: Double (read-only)` | `Double` | The view size in device pixels, set with SetSize or Render. |
| `ContentWidth: Double (read-only)` | `Double` | The size of the whole layout in device pixels. |
| `ContentHeight: Double (read-only)` | `Double` | The size of the whole layout in device pixels. |
| `ScrollOffset: Double` | `Double` | The scroll position along the scroll axis, from 0 to MaxScroll. |
| `MaxScroll: Double (read-only)` | `Double` | The largest scroll offset, 0 when everything fits. |
| `Focused: Boolean` | `Boolean` | The host has the keyboard focus, so the focused tile gets the focus ring. |
| `FocusedTile: TsgcDashboardTileLauncherTile` | [TsgcDashboardTileLauncherTile](./TsgcDashboardTileLauncherTile.md) | The tile with the keyboard focus, nil when none. |
| `HotTile: TsgcDashboardTileLauncherTile` | [TsgcDashboardTileLauncherTile](./TsgcDashboardTileLauncherTile.md) | The tile under the mouse and the tile being pressed, set by the host controls. |
| `PressedTile: TsgcDashboardTileLauncherTile` | [TsgcDashboardTileLauncherTile](./TsgcDashboardTileLauncherTile.md) | The tile under the mouse and the tile being pressed, set by the host controls. |
| `Groups: TsgcDashboardTileLauncherGroups` | [TsgcDashboardTileLauncherGroups](./TsgcDashboardTileLauncherGroups.md) | The groups, see Groups. |
| `Tiles: TsgcDashboardTileLauncherTiles` | [TsgcDashboardTileLauncherTiles](./TsgcDashboardTileLauncherTiles.md) | The tiles, see Tiles. |
| `Orientation: TsgcDashboardTileLauncherOrientation` | [TsgcDashboardTileLauncherOrientation](./TsgcDashboardTileLauncherOrientation.md) | dtoHorizontal (default): groups side by side, horizontal scroll. dtoVertical: groups stacked, vertical scroll. |
| `CellSize: Integer` | `Integer` | Size of one cell, 96 dpi pixels. Default 48. |
| `Spacing: Integer` | `Integer` | Space between two cells, 96 dpi pixels. Default 4. |
| `GroupColumns: Integer` | `Integer` | Number of cells in one row of a group. Default 6. |
| `GroupSpacing: Integer` | `Integer` | Space between two groups, 96 dpi pixels. Default 32. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | utDefault (default, follows the application theme), utLight or utDark. The tile palette, the captions, the badge, the focus ring and the scroll bar come from the theme. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | The launcher must be painted again. The controls use it to schedule a frame. |
| `OnTileClick: TsgcDashboardTileLauncherTileEvent` | [TsgcDashboardTileLauncherTileEvent](./TsgcDashboardTileLauncherTileEvent.md) | procedure(Sender: TObject; Tile: TsgcDashboardTileLauncherTile). A tile was clicked, or Enter or Space was pressed on the focused tile. |
| `OnGetImage: TsgcDashboardTileLauncherGetImageEvent` | [TsgcDashboardTileLauncherGetImageEvent](./TsgcDashboardTileLauncherGetImageEvent.md) | The host fills aImage with the image aImageIndex at aSize x aSize device pixels. The controls handle it with their Images. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
procedure SetSize(aWidth, aHeight: Double);
function TileAt(X, Y: Double): TsgcDashboardTileLauncherTile;
function TileRect(Tile: TsgcDashboardTileLauncherTile): TsgcUIRect;
procedure ScrollToTile(Tile: TsgcDashboardTileLauncherTile);
procedure ScrollBy(aDelta: Double);
function HitTest(X, Y: Double): TsgcDashboardTileLauncherHit;
function GroupRect(aGroupIndex: Integer): TsgcUIRect;
function ScrollBarRect: TsgcUIRect;
function ScrollThumbRect: TsgcUIRect;
function ScrollOffsetOfThumb(aThumbPos: Double): Double;
function MoveFocus(aDirection: TsgcDashboardTileLauncherDirection): Boolean;
function ClickTile(Tile: TsgcDashboardTileLauncherTile): Boolean;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

| Methods | Description |
| --- | --- |
| `BeginUpdate` | Batch changes: one layout and one OnChange at the last EndUpdate. |
| `EndUpdate` | Batch changes: one layout and one OnChange at the last EndUpdate. |
| `SetSize` | Sets the view size in device pixels. |
| `TileAt` | The tile under a view point, nil when none. Hidden tiles are never returned. |
| `TileRect` | The view rectangle of a placed tile, empty for a hidden tile. |
| `ScrollToTile` | Scrolls the least amount that shows the whole tile. |
| `ScrollBy` | Scrolls by aDelta device pixels along the scroll axis. |
| `HitTest` | What is under a view point: Kind (dthNone, dthTile, dthGroupCaption, dthScrollTrack or dthScrollThumb), Tile and GroupIndex. |
| `GroupRect` | The caption rectangle of a group in the view, empty when it is not shown. |
| `ScrollBarRect` | The overlay scroll bar track and thumb, empty when nothing scrolls. |
| `ScrollThumbRect` | The overlay scroll bar track and thumb, empty when nothing scrolls. |
| `MoveFocus` | dtdLeft, dtdRight, dtdUp or dtdDown move FocusedTile to the nearest enabled tile in that direction, across groups; dtdHome and dtdEnd go to the first and the last tile. Focuses the first tile when none is focused and scrolls the tile into view. False when the focus did not move. |
| `ClickTile` | Raises OnTileClick for an enabled, visible tile. True when raised. |
| `Render` | Paints the launcher on any sgcUICore canvas, aWidth x aHeight device pixels. aScale is the HiDPI factor. |
| `SaveToPNG` | Headless output of aWidth x aHeight logical pixels. |

## Method details

### BeginUpdate

Batch changes: one layout and one OnChange at the last EndUpdate.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Batch changes: one layout and one OnChange at the last EndUpdate.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### SetSize

Sets the view size in device pixels.

```pascal
procedure SetSize(aWidth, aHeight: Double);
```

```cpp
void __fastcall SetSize(double aWidth, double aHeight);
```

### TileAt

The tile under a view point, nil when none. Hidden tiles are never returned.

```pascal
function TileAt(X, Y: Double): TsgcDashboardTileLauncherTile;
```

```cpp
TsgcDashboardTileLauncherTile * __fastcall TileAt(double X, double Y);
```

**Returns:** TsgcDashboardTileLauncherTile

### TileRect

The view rectangle of a placed tile, empty for a hidden tile.

```pascal
function TileRect(Tile: TsgcDashboardTileLauncherTile): TsgcUIRect;
```

```cpp
TsgcUIRect __fastcall TileRect(TsgcDashboardTileLauncherTile * Tile);
```

**Returns:** TsgcUIRect

### ScrollToTile

Scrolls the least amount that shows the whole tile.

```pascal
procedure ScrollToTile(Tile: TsgcDashboardTileLauncherTile);
```

```cpp
void __fastcall ScrollToTile(TsgcDashboardTileLauncherTile * Tile);
```

### ScrollBy

Scrolls by aDelta device pixels along the scroll axis.

```pascal
procedure ScrollBy(aDelta: Double);
```

```cpp
void __fastcall ScrollBy(double aDelta);
```

### HitTest

What is under a view point: Kind (dthNone, dthTile, dthGroupCaption, dthScrollTrack or dthScrollThumb), Tile and GroupIndex.

```pascal
function HitTest(X, Y: Double): TsgcDashboardTileLauncherHit;
```

```cpp
TsgcDashboardTileLauncherHit __fastcall HitTest(double X, double Y);
```

**Returns:** TsgcDashboardTileLauncherHit

### GroupRect

The caption rectangle of a group in the view, empty when it is not shown.

```pascal
function GroupRect(aGroupIndex: Integer): TsgcUIRect;
```

```cpp
TsgcUIRect __fastcall GroupRect(int aGroupIndex);
```

**Returns:** TsgcUIRect

### ScrollBarRect

The overlay scroll bar track and thumb, empty when nothing scrolls.

```pascal
function ScrollBarRect: TsgcUIRect;
```

```cpp
TsgcUIRect __fastcall ScrollBarRect();
```

**Returns:** TsgcUIRect

### ScrollThumbRect

The overlay scroll bar track and thumb, empty when nothing scrolls.

```pascal
function ScrollThumbRect: TsgcUIRect;
```

```cpp
TsgcUIRect __fastcall ScrollThumbRect();
```

**Returns:** TsgcUIRect

### MoveFocus

dtdLeft, dtdRight, dtdUp or dtdDown move FocusedTile to the nearest enabled tile in that direction, across groups; dtdHome and dtdEnd go to the first and the last tile. Focuses the first tile when none is focused and scrolls the tile into view. False when the focus did not move.

```pascal
function MoveFocus(aDirection: TsgcDashboardTileLauncherDirection): Boolean;
```

```cpp
bool __fastcall MoveFocus(TsgcDashboardTileLauncherDirection aDirection);
```

**Returns:** Boolean

### ClickTile

Raises OnTileClick for an enabled, visible tile. True when raised.

```pascal
function ClickTile(Tile: TsgcDashboardTileLauncherTile): Boolean;
```

```cpp
bool __fastcall ClickTile(TsgcDashboardTileLauncherTile * Tile);
```

**Returns:** Boolean

### Render

Paints the launcher on any sgcUICore canvas, aWidth x aHeight device pixels. aScale is the HiDPI factor.

```pascal
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall Render(TsgcUICanvas * aCanvas, int aWidth, int aHeight, double aScale = 1);
```

### SaveToPNG

Headless output of aWidth x aHeight logical pixels.

```pascal
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall SaveToPNG(TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
```

