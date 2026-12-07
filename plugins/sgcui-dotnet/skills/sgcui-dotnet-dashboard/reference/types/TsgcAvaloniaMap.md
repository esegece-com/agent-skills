# TsgcAvaloniaMap

namespace: esegece.sgcMaps
assembly: esegece.sgcMaps.Avalonia

## Properties

| Property | Type |
| --- | --- |
| `double Bearing { get; set; }` | `double` |
| `double CenterLatitude { get; set; }` | `double` |
| `double CenterLongitude { get; set; }` | `double` |
| `MapItemCollection<Circle> Circles { get; }` | [MapItemCollection<Circle>](MapItemCollection`1.md) |
| `string ColorMember { get; set; }` | `string` |
| `string DataMember { get; set; }` | `string` |
| `string DraggableMember { get; set; }` | `string` |
| `uint FrameCount { get; }` | `uint` |
| `MapItemCollection<Heatmap> Heatmaps { get; }` | [MapItemCollection<Heatmap>](MapItemCollection`1.md) |
| `IEnumerable ItemsSource { get; set; }` | `IEnumerable` |
| `MapItemCollection<Label> Labels { get; }` | [MapItemCollection<Label>](MapItemCollection`1.md) |
| `string LatitudeMember { get; set; }` | `string` |
| `MapItemCollection<Layer> Layers { get; }` | [MapItemCollection<Layer>](MapItemCollection`1.md) |
| `string LongitudeMember { get; set; }` | `string` |
| `MapView Map { get; }` | [MapView](MapView.md) |
| `MarkerOptions MarkerOptions { get; }` | [MarkerOptions](MarkerOptions.md) |
| `MapItemCollection<Marker> Markers { get; }` | [MapItemCollection<Marker>](MapItemCollection`1.md) |
| `int MaxFPS { get; set; }` | `int` |
| `MapOptions Options { get; }` | [MapOptions](MapOptions.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `MapItemCollection<Polygon> Polygons { get; }` | [MapItemCollection<Polygon>](MapItemCollection`1.md) |
| `MapItemCollection<Polyline> Polylines { get; }` | [MapItemCollection<Polyline>](MapItemCollection`1.md) |
| `string PopupMember { get; set; }` | `string` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](TsgcUIPageSettings.md) |
| `MapItemCollection<Rectangle> Rectangles { get; }` | [MapItemCollection<Rectangle>](MapItemCollection`1.md) |
| `object SelectedItem { get; set; }` | `object` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `string TooltipMember { get; set; }` | `string` |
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
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](TsgcUIPageSource.md) |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](TsgcUIAccElement.md) |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `bool ShowPrintPreview()` | `bool` |

