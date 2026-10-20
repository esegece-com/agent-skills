# TsgcDiagramMinimapModel

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIARGBBuffer Cache { get; }` | [TsgcUIARGBBuffer](TsgcUIARGBBuffer.md) |
| `bool CacheValid { get; }` | `bool` |
| `TsgcDiagramDocument Document { get; set; }` | [TsgcDiagramDocument](TsgcDiagramDocument.md) |
| `bool Dragging { get; }` | `bool` |
| `int Height { get; }` | `int` |
| `TsgcDiagramRect MapBounds { get; }` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `TsgcDiagramViewport MapViewport { get; }` | [TsgcDiagramViewport](TsgcDiagramViewport.md) |
| `bool NeedsRebuild { get; set; }` | `bool` |
| `TsgcDiagramPainter Painter { get; }` | [TsgcDiagramPainter](TsgcDiagramPainter.md) |
| `int RebuildCount { get; }` | `int` |
| `double Scale { get; set; }` | `double` |
| `TsgcDiagramRect ViewRect { get; set; }` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `int Width { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `string AccessibleText()` | `string` |
| `void DocumentChanged(TsgcDiagramChanges aChanges)` | `void` |
| `bool KeyDown(int aKey, out TsgcDiagramPoint aCenter, out double aZoomFactor)` | `bool` |
| `TsgcDiagramPoint MinimapFromWorld(TsgcDiagramPoint aPoint)` | [TsgcDiagramPoint](TsgcDiagramPoint.md) |
| `bool MouseDown(double aX, double aY, out TsgcDiagramPoint aCenter)` | `bool` |
| `bool MouseMove(double aX, double aY, out TsgcDiagramPoint aCenter)` | `bool` |
| `void MouseUp()` | `void` |
| `double MouseWheel(int aDelta)` | `double` |
| `void Paint(TsgcUICanvas aCanvas)` | `void` |
| `void Rebuild()` | `void` |
| `bool RebuildIfDue(uint aTick)` | `bool` |
| `void SetSize(int aWidth, int aHeight)` | `void` |
| `void SetViewport(TsgcDiagramViewport aViewport)` | `void` |
| `TsgcDiagramRect ViewportRect()` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `TsgcDiagramPoint WorldFromMinimap(TsgcDiagramPoint aPoint)` | [TsgcDiagramPoint](TsgcDiagramPoint.md) |

