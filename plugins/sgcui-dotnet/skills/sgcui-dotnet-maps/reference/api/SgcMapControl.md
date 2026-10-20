# SgcMapControl

namespace: esegece.sgcMaps.WinForms
assembly: esegece.sgcMaps.WinForms
host: WinForms
delphi: TsgcVCLMap (unit sgcMaps_VCL)

Add `using esegece.sgcMaps.WinForms;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `double Bearing { get; set; }` | `double` |
| `double CenterLatitude { get; set; }` | `double` |
| `double CenterLongitude { get; set; }` | `double` |
| `MapItemCollection<Circle> Circles { get; }` | [MapItemCollection<Circle>](../types/MapItemCollection`1.md) |
| `MapItemCollection<Heatmap> Heatmaps { get; }` | [MapItemCollection<Heatmap>](../types/MapItemCollection`1.md) |
| `MapItemCollection<Label> Labels { get; }` | [MapItemCollection<Label>](../types/MapItemCollection`1.md) |
| `MapItemCollection<Layer> Layers { get; }` | [MapItemCollection<Layer>](../types/MapItemCollection`1.md) |
| `MapView Map { get; }` | [MapView](../types/MapView.md) |
| `MarkerOptions MarkerOptions { get; }` | [MarkerOptions](../types/MarkerOptions.md) |
| `MapItemCollection<Marker> Markers { get; }` | [MapItemCollection<Marker>](../types/MapItemCollection`1.md) |
| `MapOptions Options { get; }` | [MapOptions](../types/MapOptions.md) |
| `MapItemCollection<Polygon> Polygons { get; }` | [MapItemCollection<Polygon>](../types/MapItemCollection`1.md) |
| `MapItemCollection<Polyline> Polylines { get; }` | [MapItemCollection<Polyline>](../types/MapItemCollection`1.md) |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `MapItemCollection<Rectangle> Rectangles { get; }` | [MapItemCollection<Rectangle>](../types/MapItemCollection`1.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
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
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `bool ShowPrintPreview()` | `bool` |

