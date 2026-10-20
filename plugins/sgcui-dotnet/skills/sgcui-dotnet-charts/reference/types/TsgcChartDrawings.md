# TsgcChartDrawings

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcChartDrawing this[int Index] { get; set; }` | [TsgcChartDrawing](TsgcChartDrawing.md) |
| `TsgcChartNotifyEvent OnChange { get; set; }` | [TsgcChartNotifyEvent](TsgcChartNotifyEvent.md) |
| `object Owner { get; }` | `object` |
| `int Selected { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcChartDrawing Add()` | [TsgcChartDrawing](TsgcChartDrawing.md) |
| `bool AnchorPixels(int aIndex, out double aX1, out double aY1, out double aX2, out double aY2, out TsgcUIRect aPlot)` | `bool` |
| `void Assign(TsgcChartDrawings Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `bool DeleteSelected()` | `bool` |
| `void Draw(TsgcUICanvas aCanvas, double aScale)` | `void` |
| `void DrawSelection(TsgcUICanvas aCanvas, double aScale)` | `void` |
| `void EndUpdate()` | `void` |
| `int HitTest(double X, double Y, out int aHandle)` | `int` |
| `int IndexOf(TsgcChartDrawing aItem)` | `int` |
| `void LoadFromJSON(string aJSON)` | `void` |
| `bool PixelToValue(int aIndex, double X, double Y, out double aX, out double aY)` | `bool` |
| `string SaveToJSON()` | `string` |

