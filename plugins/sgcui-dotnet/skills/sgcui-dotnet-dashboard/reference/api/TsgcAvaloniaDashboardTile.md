# TsgcAvaloniaDashboardTile

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Avalonia
host: Avalonia
delphi: TsgcVCLDashboardTile, TsgcFMXDashboardTile (unit sgcDashboard_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboard_VCL

**TsgcVCLDashboardTile** is one tile of a TsgcVCLDashboard. It paints a themed card with a border, rounded corners and an optional header, and hosts any VCL control dropped into it: a chart, a map, a PDF viewer, a report preview, a KPI card or a standard control. The tile pushes its effective theme into the controls it hosts. The tile never draws the hosted controls itself.

### Data tiles

**TsgcVCLDashboardDataTile** descends from this class and is the base of the built-in tiles. It adds DataSource, CrossFilterSource, CrossFilterTarget, View, GetDesignProperties and SetDesignProperty. Descendants override DoCreateContent, DoBind, DoSaveSettings, DoLoadSettings, DoGetDesignProperties, DoSetDesignProperty and DoRaiseFilter, and register their class with sgcDashboardRegisterTileClass.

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

| Property | Type | Description |
| --- | --- | --- |
| `int Col { get; set; }` | `int` | Zero based grid column of the tile. Default -1, placed by auto-flow. |
| `int ColSpan { get; set; }` | `int` | Number of columns the tile covers. Default 3, clamped to 1 to Columns. |
| `TsgcDashboardTileCell CompactCell { get; set; }` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) | The cell of the compact breakpoint class: Col, Row, ColSpan, RowSpan and Visible. ColSpan 0 (the default) scales the wide cell, Visible False hides the tile in that class. See Responsive Layout. |
| `Control Content { get; set; }` | `Control` | |
| `bool ContentBlocked { get; }` | `bool` | |
| `int ContentPadding { get; set; }` | `int` | |
| `TsgcAvaloniaDashboard Dashboard { get; }` | `TsgcAvaloniaDashboard` | The dashboard the tile belongs to, nil when its parent is not a dashboard. |
| `uint FrameCount { get; }` | `uint` | |
| `bool Locked { get; set; }` | `bool` | The tile is never moved or resized at runtime, even when the dashboard allows it. Default False. Not in the Community edition. |
| `int MaxFPS { get; set; }` | `int` | |
| `TsgcDashboardTileCell MediumCell { get; set; }` | [TsgcDashboardTileCell](../types/TsgcDashboardTileCell.md) | The cell of the medium breakpoint class, as CompactCell. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `Thickness Padding { get; set; }` | `Thickness` | |
| `bool ParentTheme { get; set; }` | `bool` | The tile and its hosted controls follow the Theme of the dashboard. Default True. |
| `int Row { get; set; }` | `int` | Zero based grid row of the tile. Default -1, placed by auto-flow. |
| `int RowSpan { get; set; }` | `int` | Number of rows the tile covers. Default 2, at least 1. |
| `bool ShowHeader { get; set; }` | `bool` | Paints the header band with the Title. Default True. The client area of the tile starts below the header. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | Theme of the tile. Setting it clears ParentTheme. Outside a dashboard a tile with ParentTheme uses utLight. |
| `string Title { get; set; }` | `string` | Text of the tile header. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `TsgcDashboardCell GetCell()` | [TsgcDashboardCell](../types/TsgcDashboardCell.md) | The requested cell of the tile, a record with Col, Row, ColSpan and RowSpan. |
| `bool HitTest(Point point)` | `bool` | |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void SetCell(TsgcDashboardCell aCell)` | `void` | Sets Col, Row, ColSpan and RowSpan at once, with a single arrange of the dashboard. |

