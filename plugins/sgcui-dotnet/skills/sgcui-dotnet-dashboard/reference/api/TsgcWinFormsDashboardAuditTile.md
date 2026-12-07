# TsgcWinFormsDashboardAuditTile

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.WinForms
host: WinForms
delphi: TsgcVCLDashboardAuditTile, TsgcFMXDashboardAuditTile (unit sgcDashboard_ActivityTile_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `int Col { get; set; }` | `int` |
| `int ColSpan { get; set; }` | `int` |
| `TsgcDashboardAuditColumns Columns { get; set; }` | [TsgcDashboardAuditColumns](../types/TsgcDashboardAuditColumns.md) |
| `bool Compact { get; set; }` | `bool` |
| `TsgcDashboardTileCell CompactCell { get; set; }` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) |
| `bool CrossFilterSource { get; set; }` | `bool` |
| `bool CrossFilterTarget { get; set; }` | `bool` |
| `TsgcWinFormsDashboard Dashboard { get; }` | `TsgcWinFormsDashboard` |
| `TsgcDashboardDataSource DataSource { get; set; }` | [TsgcDashboardDataSource](../types/TsgcDashboardDataSource.md) |
| `Rectangle DisplayRectangle { get; }` | `Rectangle` |
| `Control EditShield { get; }` | `Control` |
| `TsgcWinFormsAuditTrail Feed { get; }` | `TsgcWinFormsAuditTrail` |
| `string FilterActorId { get; set; }` | `string` |
| `string FilterObjectType { get; set; }` | `string` |
| `string FilterText { get; set; }` | `string` |
| `string FilterVerbs { get; set; }` | `string` |
| `uint FrameCount { get; }` | `uint` |
| `bool GroupByDay { get; set; }` | `bool` |
| `ImageList Images { get; set; }` | `ImageList` |
| `bool Locked { get; set; }` | `bool` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcDashboardTileCell MediumCell { get; set; }` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) |
| `TsgcDashboardActivityModel Model { get; set; }` | `TsgcDashboardActivityModel` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ParentTheme { get; set; }` | `bool` |
| `int Row { get; set; }` | `int` |
| `int RowSpan { get; set; }` | `int` |
| `TextBox SearchBox { get; }` | `TextBox` |
| `bool ShowHeader { get; set; }` | `bool` |
| `bool ShowSearch { get; set; }` | `bool` |
| `bool Striped { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcDashboardActivityTimeStyle TimeStyle { get; set; }` | [TsgcDashboardActivityTimeStyle](../types/TsgcDashboardActivityTimeStyle.md) |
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
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcDashboardCell GetCell()` | [TsgcDashboardCell](../types/TsgcDashboardCell.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SetCell(TsgcDashboardCell aCell)` | `void` |

