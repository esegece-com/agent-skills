# TsgcDiagramPainter

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

## Properties

| Property | Type |
| --- | --- |
| `TsgcDiagramDocument Document { get; set; }` | [TsgcDiagramDocument](TsgcDiagramDocument.md) |
| `List<TsgcDiagramItem> Exclude { get; }` | `List<TsgcDiagramItem>` |
| `int FontVersion { get; }` | `int` |
| `TsgcDiagramDetail ForceDetail { get; set; }` | `TsgcDiagramDetail` |
| `bool LevelOfDetail { get; set; }` | `bool` |
| `double PlainTextSize { get; set; }` | `double` |
| `double Reach { get; }` | `double` |
| `bool ShowGrid { get; set; }` | `bool` |
| `TsgcDiagramPaintStatistics Statistics { get; }` | `TsgcDiagramPaintStatistics` |

## Methods

| Method | Returns |
| --- | --- |
| `uint BackgroundColor()` | `uint` |
| `void ClearCaches()` | `void` |
| `TsgcDiagramDetail DetailFor(TsgcDiagramViewport aViewport)` | `TsgcDiagramDetail` |
| `TsgcDiagramRect LabelBounds(TsgcDiagramConnector aConnector, int aIndex)` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `void Paint(TsgcUICanvas aCanvas, TsgcDiagramViewport aViewport)` | `void` |
| `void PaintAdorner(TsgcUICanvas aCanvas, TsgcDiagramViewport aViewport, TsgcDiagramItem aItem, bool aHandles)` | `void` |
| `void PaintItems(TsgcUICanvas aCanvas, TsgcDiagramViewport aViewport, List<TsgcDiagramItem> aItems)` | `void` |
| `void PaintRect(TsgcUICanvas aCanvas, TsgcDiagramViewport aViewport, int aLeft, int aTop, int aRight, int aBottom)` | `void` |
| `void PaintSelection(TsgcUICanvas aCanvas, TsgcDiagramViewport aViewport, bool aHandles)` | `void` |
| `void PrepareCanvas(TsgcUICanvas aCanvas)` | `void` |
| `void SetFontFile(string aRegular, string aBold)` | `void` |
| `string WrapText(string aText, double aWidth, double aHeight, double aSize, bool aBold)` | `string` |

