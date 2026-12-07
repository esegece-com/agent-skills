# TsgcDashboardTileLauncher

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard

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

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int CellSize { get; set; }` | `int` | Size of one cell, 96 dpi pixels. Default 48. |
| `double ContentHeight { get; }` | `double` | The size of the whole layout in device pixels. |
| `double ContentWidth { get; }` | `double` | The size of the whole layout in device pixels. |
| `bool Focused { get; set; }` | `bool` | The host has the keyboard focus, so the focused tile gets the focus ring. |
| `TsgcDashboardTileLauncherTile FocusedTile { get; set; }` | [TsgcDashboardTileLauncherTile](TsgcDashboardTileLauncherTile.md) | The tile with the keyboard focus, nil when none. |
| `int GroupColumns { get; set; }` | `int` | Number of cells in one row of a group. Default 6. |
| `int GroupSpacing { get; set; }` | `int` | Space between two groups, 96 dpi pixels. Default 32. |
| `TsgcDashboardTileLauncherGroups Groups { get; }` | [TsgcDashboardTileLauncherGroups](TsgcDashboardTileLauncherGroups.md) | The groups, see Groups. |
| `double Height { get; }` | `double` | The view size in device pixels, set with SetSize or Render. |
| `TsgcDashboardTileLauncherTile HotTile { get; }` | [TsgcDashboardTileLauncherTile](TsgcDashboardTileLauncherTile.md) | The tile under the mouse and the tile being pressed, set by the host controls. |
| `int LayoutCount { get; }` | `int` | |
| `double MaxScroll { get; }` | `double` | The largest scroll offset, 0 when everything fits. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | The launcher must be painted again. The controls use it to schedule a frame. |
| `TsgcUINotifyEvent OnFocusedTileChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | |
| `TsgcDashboardTileLauncherGetImageEvent OnGetImage { get; set; }` | [TsgcDashboardTileLauncherGetImageEvent](TsgcDashboardTileLauncherGetImageEvent.md) | The host fills aImage with the image aImageIndex at aSize x aSize device pixels. The controls handle it with their Images. |
| `TsgcDashboardTileLauncherTileEvent OnTileClick { get; set; }` | [TsgcDashboardTileLauncherTileEvent](TsgcDashboardTileLauncherTileEvent.md) | procedure(Sender: TObject; Tile: TsgcDashboardTileLauncherTile). A tile was clicked, or Enter or Space was pressed on the focused tile. |
| `TsgcDashboardTileLauncherOrientation Orientation { get; set; }` | [TsgcDashboardTileLauncherOrientation](TsgcDashboardTileLauncherOrientation.md) | dtoHorizontal (default): groups side by side, horizontal scroll. dtoVertical: groups stacked, vertical scroll. |
| `TsgcDashboardTileLauncherTile PressedTile { get; }` | [TsgcDashboardTileLauncherTile](TsgcDashboardTileLauncherTile.md) | The tile under the mouse and the tile being pressed, set by the host controls. |
| `double Scale { get; }` | `double` | The HiDPI factor applied to every size. Render sets it. |
| `double ScrollOffset { get; set; }` | `double` | The scroll position along the scroll axis, from 0 to MaxScroll. |
| `int Spacing { get; set; }` | `int` | Space between two cells, 96 dpi pixels. Default 4. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | utDefault (default, follows the application theme), utLight or utDark. The tile palette, the captions, the badge, the focus ring and the scroll bar come from the theme. |
| `TsgcDashboardTileLauncherTiles Tiles { get; }` | [TsgcDashboardTileLauncherTiles](TsgcDashboardTileLauncherTiles.md) | The tiles, see Tiles. |
| `double Width { get; }` | `double` | The view size in device pixels, set with SetSize or Render. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void BeginUpdate()` | `void` | Batch changes: one layout and one OnChange at the last EndUpdate. |
| `void CancelMouse()` | `void` | |
| `void ClickFocused()` | `void` | |
| `void ClickTile(TsgcDashboardTileLauncherTile aTile)` | `void` | Raises OnTileClick for an enabled, visible tile. True when raised. |
| `void EndUpdate()` | `void` | Batch changes: one layout and one OnChange at the last EndUpdate. |
| `void FocusFirst()` | `void` | |
| `void FocusLast()` | `void` | |
| `TsgcDashboardTileLauncherHit HitTest(double aX, double aY)` | [TsgcDashboardTileLauncherHit](TsgcDashboardTileLauncherHit.md) | What is under a view point: Kind (dthNone, dthTile, dthGroupCaption, dthScrollTrack or dthScrollThumb), Tile and GroupIndex. |
| `TsgcDashboardTileLauncherTile LayoutTile(int aIndex)` | [TsgcDashboardTileLauncherTile](TsgcDashboardTileLauncherTile.md) | |
| `void MouseDown(double aX, double aY)` | `void` | |
| `void MouseLeave()` | `void` | |
| `void MouseMove(double aX, double aY)` | `void` | |
| `void MouseUp(double aX, double aY)` | `void` | |
| `bool MouseWheel(int aDelta)` | `bool` | |
| `bool MoveFocus(int aDX, int aDY)` | `bool` | dtdLeft, dtdRight, dtdUp or dtdDown move FocusedTile to the nearest enabled tile in that direction, across groups; dtdHome and dtdEnd go to the first and the last tile. Focuses the first tile when none is focused and scrolls the tile into view. False when the focus did not move. |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` | Paints the launcher on any sgcUICore canvas, aWidth x aHeight device pixels. aScale is the HiDPI factor. |
| `void ScrollBy(double aDelta)` | `void` | Scrolls by aDelta device pixels along the scroll axis. |
| `void ScrollTo(double aOffset)` | `void` | |
| `void ScrollToTile(TsgcDashboardTileLauncherTile aTile)` | `void` | Scrolls the least amount that shows the whole tile. |
| `void SetSize(double aWidth, double aHeight, double aScale)` | `void` | Sets the view size in device pixels. |
| `TsgcDashboardTileLauncherTile TileAt(double aX, double aY)` | [TsgcDashboardTileLauncherTile](TsgcDashboardTileLauncherTile.md) | The tile under a view point, nil when none. Hidden tiles are never returned. |
| `bool TileCell(TsgcDashboardTileLauncherTile aTile, out int aColumn, out int aRow)` | `bool` | |
| `uint TileColor(TsgcDashboardTileLauncherTile aTile)` | `uint` | |
| `TsgcUIRect TileRect(TsgcDashboardTileLauncherTile aTile)` | [TsgcUIRect](TsgcUIRect.md) | The view rectangle of a placed tile, empty for a hidden tile. |

