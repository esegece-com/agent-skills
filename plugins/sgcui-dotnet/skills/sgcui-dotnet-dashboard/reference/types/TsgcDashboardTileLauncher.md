# TsgcDashboardTileLauncher

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard

## Properties

| Property | Type |
| --- | --- |
| `int CellSize { get; set; }` | `int` |
| `double ContentHeight { get; }` | `double` |
| `double ContentWidth { get; }` | `double` |
| `bool Focused { get; set; }` | `bool` |
| `TsgcDashboardTileLauncherTile FocusedTile { get; set; }` | [TsgcDashboardTileLauncherTile](TsgcDashboardTileLauncherTile.md) |
| `int GroupColumns { get; set; }` | `int` |
| `int GroupSpacing { get; set; }` | `int` |
| `TsgcDashboardTileLauncherGroups Groups { get; }` | [TsgcDashboardTileLauncherGroups](TsgcDashboardTileLauncherGroups.md) |
| `double Height { get; }` | `double` |
| `TsgcDashboardTileLauncherTile HotTile { get; }` | [TsgcDashboardTileLauncherTile](TsgcDashboardTileLauncherTile.md) |
| `int LayoutCount { get; }` | `int` |
| `double MaxScroll { get; }` | `double` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnFocusedTileChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcDashboardTileLauncherGetImageEvent OnGetImage { get; set; }` | [TsgcDashboardTileLauncherGetImageEvent](TsgcDashboardTileLauncherGetImageEvent.md) |
| `TsgcDashboardTileLauncherTileEvent OnTileClick { get; set; }` | [TsgcDashboardTileLauncherTileEvent](TsgcDashboardTileLauncherTileEvent.md) |
| `TsgcDashboardTileLauncherOrientation Orientation { get; set; }` | [TsgcDashboardTileLauncherOrientation](TsgcDashboardTileLauncherOrientation.md) |
| `TsgcDashboardTileLauncherTile PressedTile { get; }` | [TsgcDashboardTileLauncherTile](TsgcDashboardTileLauncherTile.md) |
| `double Scale { get; }` | `double` |
| `double ScrollOffset { get; set; }` | `double` |
| `int Spacing { get; set; }` | `int` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TsgcDashboardTileLauncherTiles Tiles { get; }` | [TsgcDashboardTileLauncherTiles](TsgcDashboardTileLauncherTiles.md) |
| `double Width { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginUpdate()` | `void` |
| `void CancelMouse()` | `void` |
| `void ClickFocused()` | `void` |
| `void ClickTile(TsgcDashboardTileLauncherTile aTile)` | `void` |
| `void EndUpdate()` | `void` |
| `void FocusFirst()` | `void` |
| `void FocusLast()` | `void` |
| `TsgcDashboardTileLauncherHit HitTest(double aX, double aY)` | [TsgcDashboardTileLauncherHit](TsgcDashboardTileLauncherHit.md) |
| `TsgcDashboardTileLauncherTile LayoutTile(int aIndex)` | [TsgcDashboardTileLauncherTile](TsgcDashboardTileLauncherTile.md) |
| `void MouseDown(double aX, double aY)` | `void` |
| `void MouseLeave()` | `void` |
| `void MouseMove(double aX, double aY)` | `void` |
| `void MouseUp(double aX, double aY)` | `void` |
| `bool MouseWheel(int aDelta)` | `bool` |
| `bool MoveFocus(int aDX, int aDY)` | `bool` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void ScrollBy(double aDelta)` | `void` |
| `void ScrollTo(double aOffset)` | `void` |
| `void ScrollToTile(TsgcDashboardTileLauncherTile aTile)` | `void` |
| `void SetSize(double aWidth, double aHeight, double aScale)` | `void` |
| `TsgcDashboardTileLauncherTile TileAt(double aX, double aY)` | [TsgcDashboardTileLauncherTile](TsgcDashboardTileLauncherTile.md) |
| `bool TileCell(TsgcDashboardTileLauncherTile aTile, out int aColumn, out int aRow)` | `bool` |
| `uint TileColor(TsgcDashboardTileLauncherTile aTile)` | `uint` |
| `TsgcUIRect TileRect(TsgcDashboardTileLauncherTile aTile)` | [TsgcUIRect](TsgcUIRect.md) |

