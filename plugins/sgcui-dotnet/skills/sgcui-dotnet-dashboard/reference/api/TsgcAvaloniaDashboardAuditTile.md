# TsgcAvaloniaDashboardAuditTile

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Avalonia
host: Avalonia
delphi: TsgcVCLDashboardAuditTile, TsgcFMXDashboardAuditTile (unit sgcDashboard_ActivityTile_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaDashboardAuditTile x:Name="AvaloniaDashboardAuditTile1" />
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
| `int Col { get; set; }` | `int` |
| `int ColSpan { get; set; }` | `int` |
| `TsgcDashboardAuditColumns Columns { get; set; }` | [TsgcDashboardAuditColumns](../types/TsgcDashboardAuditColumns.md) |
| `bool Compact { get; set; }` | `bool` |
| `TsgcDashboardTileCell CompactCell { get; set; }` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) |
| `Control Content { get; set; }` | `Control` |
| `bool ContentBlocked { get; }` | `bool` |
| `int ContentPadding { get; set; }` | `int` |
| `bool CrossFilterSource { get; set; }` | `bool` |
| `bool CrossFilterTarget { get; set; }` | `bool` |
| `TsgcAvaloniaDashboard Dashboard { get; }` | `TsgcAvaloniaDashboard` |
| `TsgcDashboardDataSource DataSource { get; set; }` | [TsgcDashboardDataSource](../types/TsgcDashboardDataSource.md) |
| `TsgcAvaloniaAuditTrail Feed { get; }` | `TsgcAvaloniaAuditTrail` |
| `string FilterActorId { get; set; }` | `string` |
| `string FilterObjectType { get; set; }` | `string` |
| `string FilterText { get; set; }` | `string` |
| `string FilterVerbs { get; set; }` | `string` |
| `uint FrameCount { get; }` | `uint` |
| `bool GroupByDay { get; set; }` | `bool` |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` |
| `bool Locked { get; set; }` | `bool` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcDashboardTileCell MediumCell { get; set; }` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) |
| `TsgcDashboardActivityModel Model { get; set; }` | `TsgcDashboardActivityModel` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `Thickness Padding { get; set; }` | `Thickness` |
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
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SetCell(TsgcDashboardCell aCell)` | `void` |

