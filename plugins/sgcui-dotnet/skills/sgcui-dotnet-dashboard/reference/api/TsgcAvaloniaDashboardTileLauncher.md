# TsgcAvaloniaDashboardTileLauncher

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Avalonia
host: Avalonia
delphi: TsgcVCLDashboardTileLauncher, TsgcFMXDashboardTileLauncher (unit sgcDashboard_TileLauncher_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaDashboardTileLauncher x:Name="AvaloniaDashboardTileLauncher1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `CellSizeProperty` | `int` | `TsgcAvaloniaDashboardTileLauncher` |
| `GroupColumnsProperty` | `int` | `TsgcAvaloniaDashboardTileLauncher` |
| `GroupSpacingProperty` | `int` | `TsgcAvaloniaDashboardTileLauncher` |
| `OrientationProperty` | `TsgcDashboardTileLauncherOrientation` | `TsgcAvaloniaDashboardTileLauncher` |
| `SpacingProperty` | `int` | `TsgcAvaloniaDashboardTileLauncher` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaDashboardTileLauncher` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int CellSize { get; set; }` | `int` | Size of one cell at 96 dpi. Default 48. A dtsSmall tile is 1 x 1 cells, dtsMedium 2 x 2, dtsWide 4 x 2 and dtsLarge 4 x 4. |
| `uint FrameCount { get; }` | `uint` | |
| `int GroupColumns { get; set; }` | `int` | Number of cells in one row of a group. Default 6. |
| `int GroupSpacing { get; set; }` | `int` | Space between two groups at 96 dpi. Default 32. |
| `TsgcDashboardTileLauncherGroups Groups { get; }` | [TsgcDashboardTileLauncherGroups](../types/TsgcDashboardTileLauncherGroups.md) | The groups: Caption and Visible, see Groups. |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` | The image list of the ImageIndex of the tiles. |
| `TsgcDashboardTileLauncher Launcher { get; }` | [TsgcDashboardTileLauncher](../types/TsgcDashboardTileLauncher.md) | The launcher model, also usable for headless PNG output. |
| `int MaxFPS { get; set; }` | `int` | |
| `TsgcDashboardTileLauncherTileEvent OnTileClick { get; set; }` | [TsgcDashboardTileLauncherTileEvent](../types/TsgcDashboardTileLauncherTileEvent.md) | procedure(Sender: TObject; Tile: TsgcDashboardTileLauncherTile). An enabled tile was clicked, or Enter or Space was pressed on the focused tile. |
| `TsgcDashboardTileLauncherOrientation Orientation { get; set; }` | [TsgcDashboardTileLauncherOrientation](../types/TsgcDashboardTileLauncherOrientation.md) | dtoHorizontal (default): groups side by side, horizontal scroll. dtoVertical: groups stacked, vertical scroll. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `int Spacing { get; set; }` | `int` | Space between two cells at 96 dpi. Default 4. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default, follows the application theme), utLight or utDark. |
| `TsgcDashboardTileLauncherTiles Tiles { get; }` | [TsgcDashboardTileLauncherTiles](../types/TsgcDashboardTileLauncherTiles.md) | The tiles: Caption, Subtitle, GroupIndex, Size, Color, ImageIndex, Badge, Enabled, Visible, Hint and Tag, see Tiles. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void BeginUpdate()` | `void` | Batch changes: one layout and one repaint at the last EndUpdate. |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `void EndUpdate()` | `void` | Batch changes: one layout and one repaint at the last EndUpdate. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void ScrollToTile(TsgcDashboardTileLauncherTile aTile)` | `void` | Scrolls the least amount that shows the whole tile. |
| `TsgcDashboardTileLauncherTile TileAt(double aX, double aY)` | [TsgcDashboardTileLauncherTile](../types/TsgcDashboardTileLauncherTile.md) | The tile at a point in client coordinates, nil when none. |
| `Rect TileRect(TsgcDashboardTileLauncherTile aTile)` | `Rect` | The rectangle of a tile in client coordinates, with the scroll offset applied. |

