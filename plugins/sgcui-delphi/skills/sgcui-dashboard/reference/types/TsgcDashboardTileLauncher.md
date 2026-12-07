# TsgcDashboardTileLauncher

kind: class
unit: sgcDashboard_TileLauncher

## Properties

| Delphi | Type |
| --- | --- |
| `OrderCount: Integer (read-only)` | `Integer` |
| `OrderTiles[Index: Integer]: TsgcDashboardTileLauncherTile (read-only)` | [TsgcDashboardTileLauncherTile](./TsgcDashboardTileLauncherTile.md) |
| `Scale: Double` | `Double` |
| `Width: Double (read-only)` | `Double` |
| `Height: Double (read-only)` | `Double` |
| `ContentWidth: Double (read-only)` | `Double` |
| `ContentHeight: Double (read-only)` | `Double` |
| `ScrollOffset: Double` | `Double` |
| `MaxScroll: Double (read-only)` | `Double` |
| `Focused: Boolean` | `Boolean` |
| `FocusedTile: TsgcDashboardTileLauncherTile` | [TsgcDashboardTileLauncherTile](./TsgcDashboardTileLauncherTile.md) |
| `HotTile: TsgcDashboardTileLauncherTile` | [TsgcDashboardTileLauncherTile](./TsgcDashboardTileLauncherTile.md) |
| `PressedTile: TsgcDashboardTileLauncherTile` | [TsgcDashboardTileLauncherTile](./TsgcDashboardTileLauncherTile.md) |
| `Groups: TsgcDashboardTileLauncherGroups` | [TsgcDashboardTileLauncherGroups](./TsgcDashboardTileLauncherGroups.md) |
| `Tiles: TsgcDashboardTileLauncherTiles` | [TsgcDashboardTileLauncherTiles](./TsgcDashboardTileLauncherTiles.md) |
| `Orientation: TsgcDashboardTileLauncherOrientation` | [TsgcDashboardTileLauncherOrientation](./TsgcDashboardTileLauncherOrientation.md) |
| `CellSize: Integer` | `Integer` |
| `Spacing: Integer` | `Integer` |
| `GroupColumns: Integer` | `Integer` |
| `GroupSpacing: Integer` | `Integer` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnTileClick: TsgcDashboardTileLauncherTileEvent` | [TsgcDashboardTileLauncherTileEvent](./TsgcDashboardTileLauncherTileEvent.md) |
| `OnGetImage: TsgcDashboardTileLauncherGetImageEvent` | [TsgcDashboardTileLauncherGetImageEvent](./TsgcDashboardTileLauncherGetImageEvent.md) |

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

