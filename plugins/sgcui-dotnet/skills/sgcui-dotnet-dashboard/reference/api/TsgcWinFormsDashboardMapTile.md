# TsgcWinFormsDashboardMapTile

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Maps.WinForms
host: WinForms
delphi: TsgcVCLDashboardMapTile, TsgcFMXDashboardMapTile (unit sgcDashboardMaps_Tile_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `int Col { get; set; }` | `int` |
| `int ColSpan { get; set; }` | `int` |
| `TsgcDashboardTileCell CompactCell { get; set; }` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) |
| `bool CrossFilterSource { get; set; }` | `bool` |
| `bool CrossFilterTarget { get; set; }` | `bool` |
| `TsgcWinFormsDashboard Dashboard { get; }` | `TsgcWinFormsDashboard` |
| `TsgcDashboardDataSource DataSource { get; set; }` | [TsgcDashboardDataSource](../types/TsgcDashboardDataSource.md) |
| `Rectangle DisplayRectangle { get; }` | `Rectangle` |
| `Control EditShield { get; }` | `Control` |
| `bool FitBounds { get; set; }` | `bool` |
| `uint FrameCount { get; }` | `uint` |
| `string LabelColumn { get; set; }` | `string` |
| `string LatitudeColumn { get; set; }` | `string` |
| `bool Locked { get; set; }` | `bool` |
| `string LongitudeColumn { get; set; }` | `string` |
| `SgcMapControl Map { get; }` | [SgcMapControl](../types/SgcMapControl.md) |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcDashboardTileCell MediumCell { get; set; }` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) |
| `EventHandler<MapItemEventArgs<Marker>> OnMarkerClick { get; set; }` | `EventHandler<MapItemEventArgs<Marker>>` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ParentTheme { get; set; }` | `bool` |
| `int Row { get; set; }` | `int` |
| `int RowSpan { get; set; }` | `int` |
| `bool ShowHeader { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `string Title { get; set; }` | `string` |
| `TsgcDashboardDataView View { get; }` | [TsgcDashboardDataView](../types/TsgcDashboardDataView.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `void DataTileColumns(IList<string> aList)` | `void` |
| `string DataTileKind()` | `string` |
| `TsgcDashboardDataSource DataTileSource()` | [TsgcDashboardDataSource](../types/TsgcDashboardDataSource.md) |
| `string DataTileValueText()` | `string` |
| `void DoMapMarkerClick(object Sender, MapItemEventArgs<Marker> e)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcDashboardCell GetCell()` | [TsgcDashboardCell](../types/TsgcDashboardCell.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SetCell(TsgcDashboardCell aCell)` | `void` |

