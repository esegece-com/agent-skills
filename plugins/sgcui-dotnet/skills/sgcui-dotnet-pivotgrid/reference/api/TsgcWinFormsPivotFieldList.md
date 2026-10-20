# TsgcWinFormsPivotFieldList

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.WinForms
host: WinForms
delphi: TsgcVCLPivotFieldList, TsgcFMXPivotFieldList (unit sgcPivotGrid_FieldList_VCL)

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool DeferUpdate { get; set; }` | `bool` |
| `TsgcPivotEngine Engine { get; set; }` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) |
| `double FontSize { get; set; }` | `double` |
| `uint FrameCount { get; }` | `uint` |
| `TsgcPivotFieldListLayout Layout { get; set; }` | [TsgcPivotFieldListLayout](../types/TsgcPivotFieldListLayout.md) |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcPivotBeforeFieldMoveEvent OnBeforeFieldMove { get; set; }` | [TsgcPivotBeforeFieldMoveEvent](../types/TsgcPivotBeforeFieldMoveEvent.md) |
| `TsgcPivotFieldMovedEvent OnFieldMoved { get; set; }` | [TsgcPivotFieldMovedEvent](../types/TsgcPivotFieldMovedEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `object PivotGrid { get; set; }` | `object` |
| `bool ShowFilterArea { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ApplyChanges()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

