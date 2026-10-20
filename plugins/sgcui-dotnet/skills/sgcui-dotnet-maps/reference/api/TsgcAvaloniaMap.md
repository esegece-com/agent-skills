# TsgcAvaloniaMap

namespace: esegece.sgcMaps
assembly: esegece.sgcMaps.Avalonia
host: Avalonia
delphi: TsgcVCLMap, TsgcFMXMap (unit sgcMaps_VCL)

Add `using esegece.sgcMaps;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

| Property | Type |
| --- | --- |
| `double Bearing { get; set; }` | `double` |
| `double CenterLatitude { get; set; }` | `double` |
| `double CenterLongitude { get; set; }` | `double` |
| `MapItemCollection<Circle> Circles { get; }` | [MapItemCollection<Circle>](../types/MapItemCollection`1.md) |
| `string ColorMember { get; set; }` | `string` |
| `string DataMember { get; set; }` | `string` |
| `string DraggableMember { get; set; }` | `string` |
| `uint FrameCount { get; }` | `uint` |
| `MapItemCollection<Heatmap> Heatmaps { get; }` | [MapItemCollection<Heatmap>](../types/MapItemCollection`1.md) |
| `IEnumerable ItemsSource { get; set; }` | `IEnumerable` |
| `MapItemCollection<Label> Labels { get; }` | [MapItemCollection<Label>](../types/MapItemCollection`1.md) |
| `string LatitudeMember { get; set; }` | `string` |
| `MapItemCollection<Layer> Layers { get; }` | [MapItemCollection<Layer>](../types/MapItemCollection`1.md) |
| `string LongitudeMember { get; set; }` | `string` |
| `MapView Map { get; }` | [MapView](../types/MapView.md) |
| `MarkerOptions MarkerOptions { get; }` | [MarkerOptions](../types/MarkerOptions.md) |
| `MapItemCollection<Marker> Markers { get; }` | [MapItemCollection<Marker>](../types/MapItemCollection`1.md) |
| `int MaxFPS { get; set; }` | `int` |
| `MapOptions Options { get; }` | [MapOptions](../types/MapOptions.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `MapItemCollection<Polygon> Polygons { get; }` | [MapItemCollection<Polygon>](../types/MapItemCollection`1.md) |
| `MapItemCollection<Polyline> Polylines { get; }` | [MapItemCollection<Polyline>](../types/MapItemCollection`1.md) |
| `string PopupMember { get; set; }` | `string` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `MapItemCollection<Rectangle> Rectangles { get; }` | [MapItemCollection<Rectangle>](../types/MapItemCollection`1.md) |
| `object SelectedItem { get; set; }` | `object` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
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
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `bool ShowPrintPreview()` | `bool` |

