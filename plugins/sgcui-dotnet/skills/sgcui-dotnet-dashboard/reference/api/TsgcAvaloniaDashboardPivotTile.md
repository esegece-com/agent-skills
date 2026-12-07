# TsgcAvaloniaDashboardPivotTile

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.PivotGrid.Avalonia
host: Avalonia
delphi: TsgcVCLDashboardPivotTile, TsgcFMXDashboardPivotTile (unit sgcDashboardPivotGrid_Tile_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaDashboardPivotTile x:Name="AvaloniaDashboardPivotTile1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `ColProperty` | `int` | `TsgcAvaloniaDashboardTile` |
| `ColSpanProperty` | `int` | `TsgcAvaloniaDashboardTile` |
| `ContentPaddingProperty` | `int` | `TsgcAvaloniaDashboardTile` |
| `CrossFilterSourceProperty` | `bool` | `TsgcAvaloniaDashboardDataTile` |
| `CrossFilterTargetProperty` | `bool` | `TsgcAvaloniaDashboardDataTile` |
| `DataSourceProperty` | `TsgcDashboardDataSource` | `TsgcAvaloniaDashboardDataTile` |
| `LockedProperty` | `bool` | `TsgcAvaloniaDashboardTile` |
| `ParentThemeProperty` | `bool` | `TsgcAvaloniaDashboardTile` |
| `RowProperty` | `int` | `TsgcAvaloniaDashboardTile` |
| `RowSpanProperty` | `int` | `TsgcAvaloniaDashboardTile` |
| `ShowHeaderProperty` | `bool` | `TsgcAvaloniaDashboardTile` |
| `TitleProperty` | `string` | `TsgcAvaloniaDashboardTile` |

## Properties

| Property | Type |
| --- | --- |
| `TsgcDashboardAggregate Aggregate { get; set; }` | [TsgcDashboardAggregate](../types/TsgcDashboardAggregate.md) |
| `int Col { get; set; }` | `int` |
| `int ColSpan { get; set; }` | `int` |
| `string ColumnField { get; set; }` | `string` |
| `TsgcDashboardTileCell CompactCell { get; set; }` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) |
| `Control Content { get; set; }` | `Control` |
| `bool ContentBlocked { get; }` | `bool` |
| `int ContentPadding { get; set; }` | `int` |
| `bool CrossFilterSource { get; set; }` | `bool` |
| `bool CrossFilterTarget { get; set; }` | `bool` |
| `TsgcAvaloniaDashboard Dashboard { get; }` | `TsgcAvaloniaDashboard` |
| `TsgcDashboardDataSource DataSource { get; set; }` | [TsgcDashboardDataSource](../types/TsgcDashboardDataSource.md) |
| `uint FrameCount { get; }` | `uint` |
| `bool Locked { get; set; }` | `bool` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcDashboardTileCell MediumCell { get; set; }` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) |
| `TsgcAvaloniaPivotHitEvent OnCellClick { get; set; }` | [TsgcAvaloniaPivotHitEvent](../types/TsgcAvaloniaPivotHitEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `Thickness Padding { get; set; }` | `Thickness` |
| `bool ParentTheme { get; set; }` | `bool` |
| `TsgcAvaloniaPivotGrid PivotGrid { get; }` | [TsgcAvaloniaPivotGrid](../types/TsgcAvaloniaPivotGrid.md) |
| `int Row { get; set; }` | `int` |
| `string RowField { get; set; }` | `string` |
| `int RowSpan { get; set; }` | `int` |
| `bool ShowHeader { get; set; }` | `bool` |
| `TsgcPivotSource_Table SourceTable { get; }` | [TsgcPivotSource_Table](../types/TsgcPivotSource_Table.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `string Title { get; set; }` | `string` |
| `string ValueField { get; set; }` | `string` |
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
| `void DoPivotCellClick(object Sender, TsgcPivotHitInfo aHit)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcDashboardCell GetCell()` | [TsgcDashboardCell](../types/TsgcDashboardCell.md) |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SetCell(TsgcDashboardCell aCell)` | `void` |

