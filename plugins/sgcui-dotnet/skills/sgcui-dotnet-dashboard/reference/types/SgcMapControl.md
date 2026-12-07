# SgcMapControl

namespace: esegece.sgcMaps.WinForms
assembly: esegece.sgcMaps.WinForms

## Properties

| Property | Type |
| --- | --- |
| `double Bearing { get; set; }` | `double` |
| `double CenterLatitude { get; set; }` | `double` |
| `double CenterLongitude { get; set; }` | `double` |
| `MapItemCollection<Circle> Circles { get; }` | [MapItemCollection<Circle>](MapItemCollection`1.md) |
| `MapItemCollection<Heatmap> Heatmaps { get; }` | [MapItemCollection<Heatmap>](MapItemCollection`1.md) |
| `MapItemCollection<Label> Labels { get; }` | [MapItemCollection<Label>](MapItemCollection`1.md) |
| `MapItemCollection<Layer> Layers { get; }` | [MapItemCollection<Layer>](MapItemCollection`1.md) |
| `MapView Map { get; }` | [MapView](MapView.md) |
| `MarkerOptions MarkerOptions { get; }` | [MarkerOptions](MarkerOptions.md) |
| `MapItemCollection<Marker> Markers { get; }` | [MapItemCollection<Marker>](MapItemCollection`1.md) |
| `MapOptions Options { get; }` | [MapOptions](MapOptions.md) |
| `MapItemCollection<Polygon> Polygons { get; }` | [MapItemCollection<Polygon>](MapItemCollection`1.md) |
| `MapItemCollection<Polyline> Polylines { get; }` | [MapItemCollection<Polyline>](MapItemCollection`1.md) |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](TsgcUIPageSettings.md) |
| `MapItemCollection<Rectangle> Rectangles { get; }` | [MapItemCollection<Rectangle>](MapItemCollection`1.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `int Zoom { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `BearingChanged` | `EventHandler` |
| `ClusterClick` | `EventHandler<ClusterClickEventArgs>` |
| `LayerChanged` | `EventHandler<MapItemEventArgs<Layer>>` |
| `MapClick` | `EventHandler<MapClickEventArgs>` |
| `MarkerClick` | `EventHandler<MapItemEventArgs<Marker>>` |
| `MarkerDrag` | `EventHandler<MapItemEventArgs<Marker>>` |
| `MarkerDragEnd` | `EventHandler<MapItemEventArgs<Marker>>` |
| `MarkerDragStart` | `EventHandler<MapItemEventArgs<Marker>>` |
| `ShapeEdited` | `EventHandler<MapItemEventArgs<MapItem>>` |
| `TileError` | `EventHandler<TileErrorEventArgs>` |
| `ZoomChanged` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](TsgcUIPageSource.md) |
| `void DrawTo(TsgcUICanvas aCanvas, double aLeft, double aTop, double aWidth, double aHeight)` | `void` |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `bool ShowPrintPreview()` | `bool` |

