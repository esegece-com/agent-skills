# TsgcAvaloniaDashboardTile

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Avalonia
host: Avalonia
delphi: TsgcVCLDashboardTile, TsgcFMXDashboardTile (unit sgcDashboard_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaDashboardTile x:Name="AvaloniaDashboardTile1" />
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
| `TsgcDashboardTileCell CompactCell { get; set; }` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) |
| `Control Content { get; set; }` | `Control` |
| `bool ContentBlocked { get; }` | `bool` |
| `int ContentPadding { get; set; }` | `int` |
| `TsgcAvaloniaDashboard Dashboard { get; }` | `TsgcAvaloniaDashboard` |
| `uint FrameCount { get; }` | `uint` |
| `bool Locked { get; set; }` | `bool` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcDashboardTileCell MediumCell { get; set; }` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `Thickness Padding { get; set; }` | `Thickness` |
| `bool ParentTheme { get; set; }` | `bool` |
| `int Row { get; set; }` | `int` |
| `int RowSpan { get; set; }` | `int` |
| `bool ShowHeader { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `string Title { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcDashboardCell GetCell()` | [TsgcDashboardCell](../types/TsgcDashboardCell.md) |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SetCell(TsgcDashboardCell aCell)` | `void` |

