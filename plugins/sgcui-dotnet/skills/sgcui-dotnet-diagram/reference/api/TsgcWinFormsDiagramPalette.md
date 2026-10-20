# TsgcWinFormsDiagramPalette

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram.WinForms
host: WinForms
delphi: TsgcVCLDiagramPalette, TsgcFMXDiagramPalette (unit sgcDiagram_VCL)

Add `using esegece.sgcDiagram;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string DragPayload { get; }` | `string` |
| `uint FrameCount { get; }` | `uint` |
| `int IconSize { get; set; }` | `int` |
| `TsgcDiagramPaletteItems Items { get; set; }` | [TsgcDiagramPaletteItems](../types/TsgcDiagramPaletteItems.md) |
| `string[] Libraries { get; set; }` | `string[]` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcDiagramPaletteModel Model { get; }` | [TsgcDiagramPaletteModel](../types/TsgcDiagramPaletteModel.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TextBox SearchBox { get; }` | `TextBox` |
| `string SearchText { get; set; }` | `string` |
| `bool ShowCaptions { get; set; }` | `bool` |
| `bool ShowSearch { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcWinFormsDiagramView View { get; set; }` | `TsgcWinFormsDiagramView` |

## Events

| Event | Handler |
| --- | --- |
| `OnItemClick` | [TsgcDiagramPaletteItemEvent](../types/TsgcDiagramPaletteItemEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `void LoadDefaultItems()` | `void` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void ResetLibraries()` | `void` |
| `bool ShouldSerializeLibraries()` | `bool` |

