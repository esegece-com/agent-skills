# TsgcWpfDashboardPivotTile

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.PivotGrid.Wpf
host: Wpf
delphi: TsgcVCLDashboardPivotTile, TsgcFMXDashboardPivotTile (unit sgcDashboardPivotGrid_Tile_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="clr-namespace:esegece.sgcDashboard;assembly=esegece.sgcDashboard.PivotGrid.Wpf"

<sgc:TsgcWpfDashboardPivotTile x:Name="WpfDashboardPivotTile1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `ColProperty` | `int` | `TsgcWpfDashboardTile` |
| `ColSpanProperty` | `int` | `TsgcWpfDashboardTile` |
| `ContentPaddingProperty` | `int` | `TsgcWpfDashboardTile` |
| `CrossFilterSourceProperty` | `bool` | `TsgcWpfDashboardDataTile` |
| `CrossFilterTargetProperty` | `bool` | `TsgcWpfDashboardDataTile` |
| `DataSourceProperty` | `TsgcDashboardDataSource` | `TsgcWpfDashboardDataTile` |
| `LockedProperty` | `bool` | `TsgcWpfDashboardTile` |
| `ParentThemeProperty` | `bool` | `TsgcWpfDashboardTile` |
| `RowProperty` | `int` | `TsgcWpfDashboardTile` |
| `RowSpanProperty` | `int` | `TsgcWpfDashboardTile` |
| `ShowHeaderProperty` | `bool` | `TsgcWpfDashboardTile` |
| `TitleProperty` | `string` | `TsgcWpfDashboardTile` |

## Properties

| Property | Type |
| --- | --- |
| `TsgcDashboardAggregate Aggregate { get; set; }` | [TsgcDashboardAggregate](../types/TsgcDashboardAggregate.md) |
| `int Col { get; set; }` | `int` |
| `int ColSpan { get; set; }` | `int` |
| `string ColumnField { get; set; }` | `string` |
| `TsgcDashboardTileCell CompactCell { get; set; }` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) |
| `UIElement Content { get; set; }` | `UIElement` |
| `bool ContentBlocked { get; }` | `bool` |
| `int ContentPadding { get; set; }` | `int` |
| `bool CrossFilterSource { get; set; }` | `bool` |
| `bool CrossFilterTarget { get; set; }` | `bool` |
| `TsgcWpfDashboard Dashboard { get; }` | `TsgcWpfDashboard` |
| `TsgcDashboardDataSource DataSource { get; set; }` | [TsgcDashboardDataSource](../types/TsgcDashboardDataSource.md) |
| `uint FrameCount { get; }` | `uint` |
| `bool Locked { get; set; }` | `bool` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcDashboardTileCell MediumCell { get; set; }` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) |
| `TsgcWpfPivotHitEvent OnCellClick { get; set; }` | [TsgcWpfPivotHitEvent](../types/TsgcWpfPivotHitEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ParentTheme { get; set; }` | `bool` |
| `TsgcWpfPivotGrid PivotGrid { get; }` | [TsgcWpfPivotGrid](../types/TsgcWpfPivotGrid.md) |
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
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SetCell(TsgcDashboardCell aCell)` | `void` |

