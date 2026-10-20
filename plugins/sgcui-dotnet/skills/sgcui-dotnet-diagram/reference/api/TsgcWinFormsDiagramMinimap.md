# TsgcWinFormsDiagramMinimap

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram.WinForms
host: WinForms
delphi: TsgcVCLDiagramMinimap, TsgcFMXDiagramMinimap (unit sgcDiagram_VCL)

Add `using esegece.sgcDiagram;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcDiagramMinimapModel Model { get; }` | [TsgcDiagramMinimapModel](../types/TsgcDiagramMinimapModel.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWinFormsDiagramView View { get; set; }` | `TsgcWinFormsDiagramView` |

## Methods

| Method | Returns |
| --- | --- |
| `string AccessibleText()` | `string` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

