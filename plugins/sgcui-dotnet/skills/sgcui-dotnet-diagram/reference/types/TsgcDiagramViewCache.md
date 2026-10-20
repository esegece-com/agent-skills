# TsgcDiagramViewCache

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

## Properties

| Property | Type |
| --- | --- |
| `int Blits { get; }` | `int` |
| `TsgcDiagramViewport CacheViewport { get; }` | [TsgcDiagramViewport](TsgcDiagramViewport.md) |
| `bool Dirty { get; }` | `bool` |
| `List<TsgcDiagramItem> DragItems { get; }` | `List<TsgcDiagramItem>` |
| `bool Dragging { get; }` | `bool` |
| `bool Interactive { get; set; }` | `bool` |
| `TsgcDiagramPainter Painter { get; }` | [TsgcDiagramPainter](TsgcDiagramPainter.md) |
| `TsgcUICanvas Raster { get; }` | [TsgcUICanvas](TsgcUICanvas.md) |
| `int Rebuilds { get; }` | `int` |
| `int Repaints { get; }` | `int` |
| `bool Valid { get; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginDrag(List<TsgcDiagramItem> aItems)` | `void` |
| `void DocumentChanged(TsgcDiagramChanges aChanges, TsgcDiagramRect aDirty, bool aAll)` | `void` |
| `void EndDrag()` | `void` |
| `void Invalidate()` | `void` |
| `void InvalidateRect(TsgcDiagramRect aRect)` | `void` |
| `void PaintDragLayer(TsgcUICanvas aCanvas, TsgcDiagramViewport aViewport)` | `void` |
| `void Render(TsgcUICanvas aCanvas, TsgcDiagramViewport aViewport)` | `void` |
| `void ResetStatistics()` | `void` |

