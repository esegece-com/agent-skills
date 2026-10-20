# MapView

namespace: esegece.sgcMaps.Rendering
assembly: esegece.sgcMaps.Rendering

## Properties

| Property | Type |
| --- | --- |
| `Marker ActivePopupMarker { get; }` | [Marker](Marker.md) |
| `double Bearing { get; set; }` | `double` |
| `double CenterLatitude { get; set; }` | `double` |
| `double CenterLongitude { get; set; }` | `double` |
| `MapItemCollection<Circle> Circles { get; }` | [MapItemCollection<Circle>](MapItemCollection`1.md) |
| `int DrawnClusterCount { get; }` | `int` |
| `int DrawnLabelCount { get; }` | `int` |
| `int DrawnMarkerCount { get; }` | `int` |
| `MapItemCollection<Heatmap> Heatmaps { get; }` | [MapItemCollection<Heatmap>](MapItemCollection`1.md) |
| `int Height { get; }` | `int` |
| `Marker HoverMarker { get; }` | [Marker](Marker.md) |
| `bool IsInertiaActive { get; }` | `bool` |
| `bool IsPanning { get; }` | `bool` |
| `MapItemCollection<Label> Labels { get; }` | [MapItemCollection<Label>](MapItemCollection`1.md) |
| `int LastRenderMissingTiles { get; }` | `int` |
| `MapItemCollection<Layer> Layers { get; }` | [MapItemCollection<Layer>](MapItemCollection`1.md) |
| `MarkerOptions MarkerOptions { get; }` | [MarkerOptions](MarkerOptions.md) |
| `MapItemCollection<Marker> Markers { get; }` | [MapItemCollection<Marker>](MapItemCollection`1.md) |
| `MapOptions Options { get; }` | [MapOptions](MapOptions.md) |
| `int PendingTileCount { get; }` | `int` |
| `MapItemCollection<Polygon> Polygons { get; }` | [MapItemCollection<Polygon>](MapItemCollection`1.md) |
| `MapItemCollection<Polyline> Polylines { get; }` | [MapItemCollection<Polyline>](MapItemCollection`1.md) |
| `MapItemCollection<Rectangle> Rectangles { get; }` | [MapItemCollection<Rectangle>](MapItemCollection`1.md) |
| `bool RightToLeft { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `Func<Layer, ITileSource> TileSourceProvider { get; set; }` | `Func<Layer, ITileSource>` |
| `int Width { get; }` | `int` |
| `int Zoom { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `BearingChanged` | `EventHandler` |
| `ClusterClick` | `EventHandler<ClusterClickEventArgs>` |
| `Invalidated` | `EventHandler` |
| `LayerChanged` | `EventHandler<MapItemEventArgs<Layer>>` |
| `LayerSwitcherClick` | `EventHandler<LayerSwitcherEventArgs>` |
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
| `Circle AddCircle(double latitude, double longitude, double radiusMeters)` | [Circle](Circle.md) |
| `Label AddLabel(double latitude, double longitude, string text)` | [Label](Label.md) |
| `Marker AddMarker(double latitude, double longitude, string popup, string tooltip)` | [Marker](Marker.md) |
| `Polygon AddPolygon()` | [Polygon](Polygon.md) |
| `Polyline AddPolyline()` | [Polyline](Polyline.md) |
| `Rectangle AddRectangle(double northLatitude, double westLongitude, double southLatitude, double eastLongitude)` | [Rectangle](Rectangle.md) |
| `string AttributionText()` | `string` |
| `void ClearMarkers()` | `void` |
| `bool ClusterAtScreen(double x, double y, out int count, out double latitude, out double longitude)` | `bool` |
| `void Dispose()` | `void` |
| `void FitBounds(double northLatitude, double westLongitude, double southLatitude, double eastLongitude, int paddingPx)` | `void` |
| `void FitToMarkers(int paddingPx)` | `void` |
| `void FitToPolyline(Polyline polyline, int paddingPx)` | `void` |
| `void HidePopup()` | `void` |
| `void Invalidate()` | `void` |
| `bool KeyDown(MapKey key)` | `bool` |
| `bool LatLonToScreen(double latitude, double longitude, out double x, out double y)` | `bool` |
| `Marker MarkerAtScreen(double x, double y)` | [Marker](Marker.md) |
| `void Pinch(double x, double y, double scaleDelta)` | `void` |
| `void PinchEnd()` | `void` |
| `void PointerCancel()` | `void` |
| `void PointerDown(double x, double y, MapMouseButton button, MapModifiers modifiers)` | `void` |
| `void PointerMove(double x, double y, MapModifiers modifiers)` | `void` |
| `void PointerUp(double x, double y, MapMouseButton button, MapModifiers modifiers)` | `void` |
| `void RefreshTiles()` | `void` |
| `void Render(SKCanvas canvas, int width, int height, bool includeControls)` | `void` |
| `SKImage RenderToImage(int width, int height, bool includeControls, TimeSpan? tileTimeout)` | `SKImage` |
| `void RenderToPng(string fileName, int width, int height, bool includeControls, TimeSpan? tileTimeout)` | `void` |
| `void Rotate(double deltaDegrees)` | `void` |
| `bool ScreenToLatLon(double x, double y, out double latitude, out double longitude)` | `bool` |
| `void SetCenter(double latitude, double longitude)` | `void` |
| `void SetLayerVisible(int index, bool visible)` | `void` |
| `void SetSize(int width, int height)` | `void` |
| `void ShowPopup(Marker marker)` | `void` |
| `bool StepInertia()` | `bool` |
| `bool WaitForTiles(TimeSpan timeout)` | `bool` |
| `bool Wheel(double x, double y, double delta)` | `bool` |
| `void ZoomIn()` | `void` |
| `void ZoomOut()` | `void` |

