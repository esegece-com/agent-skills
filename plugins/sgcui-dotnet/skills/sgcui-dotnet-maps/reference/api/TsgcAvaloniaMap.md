# TsgcAvaloniaMap

namespace: esegece.sgcMaps
assembly: esegece.sgcMaps.Avalonia
host: Avalonia
delphi: TsgcVCLMap, TsgcFMXMap (unit sgcMaps_VCL)

Add `using esegece.sgcMaps;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_VCL

The VCL map control. It descends from TCustomControl and draws the tiles and the overlays itself, so it needs no browser, no WebView and no JavaScript. On Lazarus the same class is the LCL map control, which shows tiles from a folder only because it cannot download tiles (see Lazarus).

The control shows the collections of the map model. Add a tile layer to **Layers**, set the view with **SetCenter** and **Zoom**, and add markers and shapes with the Add methods or directly to their collections. The user pans with the mouse, zooms with the wheel or the zoom buttons, and rotates the map with Ctrl+drag or a right drag when **Options.RotationEnabled** is True.

### Theme

The zoom buttons, the compass, the layer switcher, the scale bar, the attribution, the marker pop up, the source error box and the edit handles are drawn with the theme of the Theme property. Under a theme preset with UseDefStyle, such as Fluent, they take the control fill, border, text and accent colours and the corners of the preset (RadiusSmall for the buttons, RadiusOverlay for the pop up and the panels), and the scale bar and the attribution sit on a translucent rounded plate in the Overlay colour, so they stay readable over light and dark tiles. Under Classic they keep the white and grey look of the earlier versions. The tiles, the shapes, the markers, the clusters and the labels are map content and keep their own colours. TsgcFMXMap has the same property. See Theme Presets.

In .NET, SgcMapControl (Windows Forms), TsgcWpfMap (WPF) and TsgcAvaloniaMap (Avalonia) have the same Theme property, utDefault by default, which sets Map.Theme of their MapView engine: the zoom, layer switcher and compass buttons, the scale bar, the attribution, the pop ups, the source error box and the edit handles follow the same rules. While Theme is utDefault, the control repaints when the application theme changes, and its focus ring follows Theme. In Avalonia the property hides the Theme property of StyledElement (the ControlTheme), as in the sgcGrid and sgcGauges controls for Avalonia.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaMap x:Name="AvaloniaMap1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `BearingProperty` | `double` | `TsgcAvaloniaMap` |
| `CenterLatitudeProperty` | `double` | `TsgcAvaloniaMap` |
| `CenterLongitudeProperty` | `double` | `TsgcAvaloniaMap` |
| `ColorMemberProperty` | `string` | `TsgcAvaloniaMap` |
| `DataMemberProperty` | `string` | `TsgcAvaloniaMap` |
| `DraggableMemberProperty` | `string` | `TsgcAvaloniaMap` |
| `ItemsSourceProperty` | `IEnumerable` | `TsgcAvaloniaMap` |
| `LatitudeMemberProperty` | `string` | `TsgcAvaloniaMap` |
| `LongitudeMemberProperty` | `string` | `TsgcAvaloniaMap` |
| `PopupMemberProperty` | `string` | `TsgcAvaloniaMap` |
| `SelectedItemProperty` | `object` | `TsgcAvaloniaMap` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaMap` |
| `TooltipMemberProperty` | `string` | `TsgcAvaloniaMap` |
| `ZoomProperty` | `int` | `TsgcAvaloniaMap` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `double Bearing { get; set; }` | `double` | |
| `double CenterLatitude { get; set; }` | `double` | Latitude of the center of the view, in decimal degrees (WGS 84). |
| `double CenterLongitude { get; set; }` | `double` | Longitude of the center of the view, in decimal degrees (WGS 84). |
| `MapItemCollection<Circle> Circles { get; }` | [MapItemCollection<Circle>](../types/MapItemCollection`1.md) | Circles: CenterLat, CenterLon, RadiusMeters, FillColor, StrokeColor, StrokeWidth and FillOpacity. |
| `string ColorMember { get; set; }` | `string` | |
| `string DataMember { get; set; }` | `string` | |
| `string DraggableMember { get; set; }` | `string` | |
| `uint FrameCount { get; }` | `uint` | |
| `MapItemCollection<Heatmap> Heatmaps { get; }` | [MapItemCollection<Heatmap>](../types/MapItemCollection`1.md) | Heatmaps of weighted points, with the gradients mhgDefault, mhgFire, mhgCool and mhgGrayscale. |
| `IEnumerable ItemsSource { get; set; }` | `IEnumerable` | |
| `MapItemCollection<Label> Labels { get; }` | [MapItemCollection<Label>](../types/MapItemCollection`1.md) | Text labels anchored to a coordinate. |
| `string LatitudeMember { get; set; }` | `string` | |
| `MapItemCollection<Layer> Layers { get; }` | [MapItemCollection<Layer>](../types/MapItemCollection`1.md) | Tile layers, drawn in collection order. See the layer properties below. |
| `string LongitudeMember { get; set; }` | `string` | |
| `MapView Map { get; }` | [MapView](../types/MapView.md) | |
| `MarkerOptions MarkerOptions { get; }` | [MarkerOptions](../types/MarkerOptions.md) | Default marker size, color and font, and Clustering (Enabled, GridSize, MinClusterSize, Color, FontColor, ZoomOnClick, MaxZoom). |
| `MapItemCollection<Marker> Markers { get; }` | [MapItemCollection<Marker>](../types/MapItemCollection`1.md) | Markers: Latitude, Longitude, PopupText, TooltipText, Color, IconBitmap, AnchorX, AnchorY, Draggable, Visible, Tag and Data. |
| `int MaxFPS { get; set; }` | `int` | |
| `MapOptions Options { get; }` | [MapOptions](../types/MapOptions.md) | View options: MinZoom, MaxZoom, TileSize, ShowZoomControls, ShowScaleBar, ShowAttribution, AttributionText, BackgroundColor, DragEnabled, ZoomEnabled, Bearing, RotationEnabled and ShowLayerSwitcher. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `MapItemCollection<Polygon> Polygons { get; }` | [MapItemCollection<Polygon>](../types/MapItemCollection`1.md) | Filled polygons, with holes. |
| `MapItemCollection<Polyline> Polylines { get; }` | [MapItemCollection<Polyline>](../types/MapItemCollection`1.md) | Lines: AddPoint, Color, Width, Opacity, Dashed, Geodesic, Editable, Visible and Tag. |
| `string PopupMember { get; set; }` | `string` | |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `MapItemCollection<Rectangle> Rectangles { get; }` | [MapItemCollection<Rectangle>](../types/MapItemCollection`1.md) | Filled rectangles given by their north, west, south and east edges. |
| `object SelectedItem { get; set; }` | `object` | |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | The theme of the controls drawn over the map. utDefault follows the application theme. See Theme below. |
| `string TooltipMember { get; set; }` | `string` | |
| `int Zoom { get; set; }` | `int` | Zoom level, limited by Options.MinZoom and Options.MaxZoom. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `BearingChanged` | `EventHandler` | |
| `ClusterClick` | `EventHandler<ClusterClickEventArgs>` | |
| `LayerChanged` | `EventHandler<MapItemEventArgs<Layer>>` | |
| `MapClick` | `EventHandler<MapClickEventArgs>` | |
| `MarkerClick` | `EventHandler<MapItemEventArgs<Marker>>` | |
| `MarkerDrag` | `EventHandler<MapItemEventArgs<Marker>>` | |
| `MarkerDragEnd` | `EventHandler<MapItemEventArgs<Marker>>` | |
| `MarkerDragStart` | `EventHandler<MapItemEventArgs<Marker>>` | |
| `ShapeEdited` | `EventHandler<MapItemEventArgs<MapItem>>` | |
| `TileError` | `EventHandler<TileErrorEventArgs>` | |
| `ZoomChanged` | `EventHandler` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) | Returns a new page source (TsgcMapPrintSource) with the current content of the map, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `void ExportToPDF(string aFileName)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `void ExportToPDF(Stream aStream)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Print(bool aShowDialog)` | `void` | Prints the map. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing. |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `bool ShowPrintPreview()` | `bool` | Shows the modal print preview of the map and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview. |

