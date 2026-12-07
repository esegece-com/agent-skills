# TsgcVCLMap

kind: class
unit: sgcMaps_VCL

## Overview

**Unit:** sgcMaps_VCL

The VCL map control. It descends from TCustomControl and draws the tiles and the overlays itself, so it needs no browser, no WebView and no JavaScript. On Lazarus the same class is the LCL map control, which shows tiles from a folder only because it cannot download tiles (see Lazarus).

The control shows the collections of the map model. Add a tile layer to **Layers**, set the view with **SetCenter** and **Zoom**, and add markers and shapes with the Add methods or directly to their collections. The user pans with the mouse, zooms with the wheel or the zoom buttons, and rotates the map with Ctrl+drag or a right drag when **Options.RotationEnabled** is True.

### Theme

The zoom buttons, the compass, the layer switcher, the scale bar, the attribution, the marker pop up, the source error box and the edit handles are drawn with the theme of the Theme property. Under a theme preset with UseDefStyle, such as Fluent, they take the control fill, border, text and accent colours and the corners of the preset (RadiusSmall for the buttons, RadiusOverlay for the pop up and the panels), and the scale bar and the attribution sit on a translucent rounded plate in the Overlay colour, so they stay readable over light and dark tiles. Under Classic they keep the white and grey look of the earlier versions. The tiles, the shapes, the markers, the clusters and the labels are map content and keep their own colours. TsgcFMXMap has the same property. See Theme Presets.

### Example: Setting up the map

An OnCreate handler that adds an OpenStreetMap layer, centers the view and adds a marker, a line and a circle.

```pascal
procedure TForm1.FormCreate(Sender: TObject);
var
  oLayer: TsgcMapLayer;
  oLine: TsgcMapPolyline;
  oCircle: TsgcMapCircle;
begin
  // base layer: OpenStreetMap tiles, cached on disk
  oLayer := sgcVCLMap1.Layers.Add;
  oLayer.Name := 'OpenStreetMap';
  oLayer.Provider := mtpOpenStreetMap;
  sgcMapApplyProvider(oLayer);
  oLayer.CacheFolder := ExtractFilePath(ParamStr(0)) + 'tile_cache';

  // center on Madrid
  sgcVCLMap1.SetCenter(40.4168, -3.7038);
  sgcVCLMap1.Zoom := 12;

  // a marker with a popup text and a tooltip
  sgcVCLMap1.AddMarker(40.4153, -3.6844, 'Retiro Park', 'Click for details');

  // a polyline between two points
  oLine := sgcVCLMap1.AddPolyline;
  oLine.AddPoint(40.4168, -3.7038);
  oLine.AddPoint(40.4153, -3.6844);
  oLine.Width := 4;

  // a circle with a radius of 500 meters
  oCircle := sgcVCLMap1.AddCircle(40.4168, -3.7038, 500);
  oCircle.FillOpacity := 0.2;
end;
```

### Example: Events and snapshots

```pascal
procedure TForm1.sgcVCLMap1MarkerClick(Sender: TObject; aMarker: TsgcMapMarker);
begin
  sgcVCLMap1.ShowPopup(aMarker);
end;

procedure TForm1.sgcVCLMap1MapClick(Sender: TObject; aLat, aLon: Double);
begin
  memoLog.Lines.Add(Format('Clicked at %.5f, %.5f', [aLat, aLon]));
end;

procedure TForm1.btnSnapshotClick(Sender: TObject);
begin
  // renders the current view into an 800 x 600 PNG file
  sgcVCLMap1.SaveToPNG('map.png', 800, 600);
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `DrawnClusterCount: Integer (read-only)` | `Integer` | Clusters drawn in the last paint. Read only. |
| `DrawnMarkerCount: Integer (read-only)` | `Integer` | Markers drawn in the last paint. Read only. |
| `ActivePopupMarker: TsgcMapMarker (read-only)` | [TsgcMapMarker](./TsgcMapMarker.md) | The marker whose popup is open, or nil. Read only. |
| `LastRenderMissingTiles: Integer (read-only)` | `Integer` | Tiles that were not available yet in the last paint. Read only. |
| `DrawnLabelCount: Integer (read-only)` | `Integer` | Labels drawn in the last paint. Read only. |
| `AccessibleName: string` | `string` |  |
| `AccessibleDescription: string` | `string` |  |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | The theme of the controls drawn over the map. utDefault follows the application theme. See Theme below. |
| `CenterLatitude: Double` | `Double` | Latitude of the center of the view, in decimal degrees (WGS 84). |
| `CenterLongitude: Double` | `Double` | Longitude of the center of the view, in decimal degrees (WGS 84). |
| `Zoom: Integer` | `Integer` | Zoom level, limited by Options.MinZoom and Options.MaxZoom. |
| `Layers: TsgcMapLayers` | [TsgcMapLayers](./TsgcMapLayers.md) | Tile layers, drawn in collection order. See the layer properties below. |
| `Markers: TsgcMapMarkers` | [TsgcMapMarkers](./TsgcMapMarkers.md) | Markers: Latitude, Longitude, PopupText, TooltipText, Color, IconBitmap, AnchorX, AnchorY, Draggable, Visible, Tag and Data. |
| `Options: TsgcMapOptions` | [TsgcMapOptions](./TsgcMapOptions.md) | View options: MinZoom, MaxZoom, TileSize, ShowZoomControls, ShowScaleBar, ShowAttribution, AttributionText, BackgroundColor, DragEnabled, ZoomEnabled, Bearing, RotationEnabled and ShowLayerSwitcher. |
| `MarkerOptions: TsgcMapMarkerOptions` | [TsgcMapMarkerOptions](./TsgcMapMarkerOptions.md) | Default marker size, color and font, and Clustering (Enabled, GridSize, MinClusterSize, Color, FontColor, ZoomOnClick, MaxZoom). |
| `Polylines: TsgcMapPolylines` | [TsgcMapPolylines](./TsgcMapPolylines.md) | Lines: AddPoint, Color, Width, Opacity, Dashed, Geodesic, Editable, Visible and Tag. |
| `Polygons: TsgcMapPolygons` | [TsgcMapPolygons](./TsgcMapPolygons.md) | Filled polygons, with holes. |
| `Circles: TsgcMapCircles` | [TsgcMapCircles](./TsgcMapCircles.md) | Circles: CenterLat, CenterLon, RadiusMeters, FillColor, StrokeColor, StrokeWidth and FillOpacity. |
| `Labels: TsgcMapLabels` | [TsgcMapLabels](./TsgcMapLabels.md) | Text labels anchored to a coordinate. |
| `Rectangles: TsgcMapRectangles` | [TsgcMapRectangles](./TsgcMapRectangles.md) | Filled rectangles given by their north, west, south and east edges. |
| `Heatmaps: TsgcMapHeatmaps` | [TsgcMapHeatmaps](./TsgcMapHeatmaps.md) | Heatmaps of weighted points, with the gradients mhgDefault, mhgFire, mhgCool and mhgGrayscale. |
| `Align` |  |  |
| `Anchors: TAnchors` | `TAnchors` |  |
| `Color` |  |  |
| `Font: TFont` | `TFont` |  |
| `Visible: Boolean` | `Boolean` |  |
| `PopupMenu` |  |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |  |
| `ParentBiDiMode: Boolean` | `Boolean` |  |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnMarkerClick: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) | A click on a marker. |
| `OnMarkerDragStart: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) | The user drags a marker whose Draggable property is True. |
| `OnMarkerDrag: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) | The user drags a marker whose Draggable property is True. |
| `OnMarkerDragEnd: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) | The user drags a marker whose Draggable property is True. |
| `OnShapeEdited: TsgcMapShapeEditedEvent` | [TsgcMapShapeEditedEvent](./TsgcMapShapeEditedEvent.md) | The user moved a vertex of an editable polyline, polygon or rectangle. |
| `OnLayerChanged: TsgcMapLayerChangedEvent` | [TsgcMapLayerChangedEvent](./TsgcMapLayerChangedEvent.md) | The user picked another layer in the layer switcher. |
| `OnClusterClick: TsgcMapClusterClickEvent` | [TsgcMapClusterClickEvent](./TsgcMapClusterClickEvent.md) | A click on a cluster, with its size and position. Set aHandled to True to handle the click yourself. |
| `OnBearingChanged: TNotifyEvent` | `TNotifyEvent` | The map was rotated. |
| `OnMapClick: TsgcMapClickEvent` | [TsgcMapClickEvent](./TsgcMapClickEvent.md) | A click on the map, with its latitude and longitude. |
| `OnZoomChanged: TNotifyEvent` | `TNotifyEvent` | The zoom level changed. |
| `OnTileError: TsgcMapTileErrorEvent` | [TsgcMapTileErrorEvent](./TsgcMapTileErrorEvent.md) | A tile could not be loaded, with the layer, the tile coordinates and the error. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |  |

## Methods

```pascal
procedure SetCenter(aLat, aLon: Double);
procedure ZoomIn;
procedure ZoomOut;
procedure AddMarker(aLat, aLon: Double; const aPopup: string = ''; const aTooltip: string = '');
procedure ClearMarkers;
function AddPolyline: TsgcMapPolyline;
function AddPolygon: TsgcMapPolygon;
function AddCircle(aLat, aLon, aRadiusMeters: Double): TsgcMapCircle;
procedure RefreshTiles;
function MarkerAtScreen(aX, aY: Integer): TsgcMapMarker;
function AddLabel(aLat, aLon: Double; const aText: string): TsgcMapLabel;
function AddRectangle(aNorthLat, aWestLon, aSouthLat, aEastLon: Double): TsgcMapRectangle;
procedure SetLayerVisible(aIndex: Integer; aVisible: Boolean);
function AttributionText: string;
function ClusterAtScreen(aX, aY: Integer; out aCount: Integer; out aLat, aLon: Double): Boolean;
procedure FitBounds(aNorthLat, aWestLon, aSouthLat, aEastLon: Double; aPaddingPx: Integer = 20);
procedure FitToMarkers(aPaddingPx: Integer = 20);
procedure FitToPolyline(aPolyline: TsgcMapPolyline; aPaddingPx: Integer = 20);
procedure ShowPopup(aMarker: TsgcMapMarker);
procedure HidePopup;
procedure RenderToBitmap(aBitmap: TBitmap; aIncludeControls: Boolean = False);
procedure SaveToBMP(const aFileName: string; aWidth, aHeight: Integer; aIncludeControls: Boolean = False);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aIncludeControls: Boolean = False);
function CreatePrintSource: TsgcUIPageSource;
procedure DrawTo(aCanvas: TsgcUICanvas; aLeft, aTop, aWidth, aHeight: Double);
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
function GetAccRoot: TsgcUIAccElement;
```

| Methods | Description |
| --- | --- |
| `SetCenter` | Moves the center of the view. |
| `ZoomIn` | Changes the zoom by one level. |
| `ZoomOut` | Changes the zoom by one level. |
| `AddMarker` | Adds a marker with an optional popup text and tooltip. |
| `ClearMarkers` | Removes every marker. |
| `AddPolyline` | Adds an empty polyline; add its points with AddPoint. |
| `AddPolygon` | Adds an empty polygon. |
| `AddCircle` | Adds a circle. |
| `RefreshTiles` | Reloads the tiles of the view. |
| `MarkerAtScreen` | The marker at a point of the control, or nil. |
| `AddLabel` | Adds a text label. |
| `AddRectangle` | Adds a rectangle. |
| `SetLayerVisible` | Shows or hides a layer. Showing a base layer hides the other base layers, which is also what the layer switcher does. |
| `AttributionText` | The attribution of the visible layers. |
| `ClusterAtScreen` | True when a cluster is at a point of the control, with its size and position. |
| `FitBounds` | Centers and zooms the view to show an area. |
| `FitToMarkers` | Centers and zooms the view to show every marker. |
| `FitToPolyline` | Centers and zooms the view to show a polyline, for example a route. |
| `ShowPopup` | Opens or closes the popup of a marker. |
| `HidePopup` | Opens or closes the popup of a marker. |
| `RenderToBitmap` | Draws the current view into a bitmap. |
| `SaveToBMP` | Renders the view at the given size into a PNG or BMP file. Works with no parent window. |
| `SaveToPNG` | Renders the view at the given size into a PNG or BMP file. Works with no parent window. |
| `CreatePrintSource` | Returns a new page source (TsgcMapPrintSource) with the current content of the map, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `DrawTo` | Draws the current view as the print source does (the map at the size of the control, without the zoom buttons, the layer switcher and the compass, missing tiles waited for) scaled into the rectangle aLeft, aTop, aWidth, aHeight of aCanvas. aCanvas is any TsgcUICanvas (raster, SVG or PDF), and the map is never mirrored. Nothing is drawn when aCanvas is nil or the rectangle is empty. The dashboard map tile uses it to print and to export the map. See Printing. |
| `Print` | Prints the map. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing. |
| `ShowPrintPreview` | Shows the modal print preview of the map and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview. |
| `ExportToPDF` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |

## Method details

### SetCenter

Moves the center of the view.

```pascal
procedure SetCenter(aLat, aLon: Double);
```

```cpp
void __fastcall SetCenter(double aLat, double aLon);
```

### ZoomIn

Changes the zoom by one level.

```pascal
procedure ZoomIn;
```

```cpp
void __fastcall ZoomIn();
```

### ZoomOut

Changes the zoom by one level.

```pascal
procedure ZoomOut;
```

```cpp
void __fastcall ZoomOut();
```

### AddMarker

Adds a marker with an optional popup text and tooltip.

```pascal
procedure AddMarker(aLat, aLon: Double; const aPopup: string = ''; const aTooltip: string = '');
```

```cpp
void __fastcall AddMarker(double aLat, double aLon, const UnicodeString aPopup = '', const UnicodeString aTooltip = '');
```

### ClearMarkers

Removes every marker.

```pascal
procedure ClearMarkers;
```

```cpp
void __fastcall ClearMarkers();
```

### AddPolyline

Adds an empty polyline; add its points with AddPoint.

```pascal
function AddPolyline: TsgcMapPolyline;
```

```cpp
TsgcMapPolyline * __fastcall AddPolyline();
```

### AddPolygon

Adds an empty polygon.

```pascal
function AddPolygon: TsgcMapPolygon;
```

```cpp
TsgcMapPolygon * __fastcall AddPolygon();
```

### AddCircle

Adds a circle.

```pascal
function AddCircle(aLat, aLon, aRadiusMeters: Double): TsgcMapCircle;
```

```cpp
TsgcMapCircle * __fastcall AddCircle(double aLat, double aLon, double aRadiusMeters);
```

### RefreshTiles

Reloads the tiles of the view.

```pascal
procedure RefreshTiles;
```

```cpp
void __fastcall RefreshTiles();
```

### MarkerAtScreen

The marker at a point of the control, or nil.

```pascal
function MarkerAtScreen(aX, aY: Integer): TsgcMapMarker;
```

```cpp
TsgcMapMarker * __fastcall MarkerAtScreen(int aX, int aY);
```

### AddLabel

Adds a text label.

```pascal
function AddLabel(aLat, aLon: Double; const aText: string): TsgcMapLabel;
```

```cpp
TsgcMapLabel * __fastcall AddLabel(double aLat, double aLon, const UnicodeString aText);
```

### AddRectangle

Adds a rectangle.

```pascal
function AddRectangle(aNorthLat, aWestLon, aSouthLat, aEastLon: Double): TsgcMapRectangle;
```

```cpp
TsgcMapRectangle * __fastcall AddRectangle(double aNorthLat, double aWestLon, double aSouthLat, double aEastLon);
```

### SetLayerVisible

Shows or hides a layer. Showing a base layer hides the other base layers, which is also what the layer switcher does.

```pascal
procedure SetLayerVisible(aIndex: Integer; aVisible: Boolean);
```

```cpp
void __fastcall SetLayerVisible(int aIndex, bool aVisible);
```

### AttributionText

The attribution of the visible layers.

```pascal
function AttributionText: string;
```

```cpp
UnicodeString __fastcall AttributionText();
```

### ClusterAtScreen

True when a cluster is at a point of the control, with its size and position.

```pascal
function ClusterAtScreen(aX, aY: Integer; out aCount: Integer; out aLat, aLon: Double): Boolean;
```

```cpp
bool __fastcall ClusterAtScreen(int aX, int aY, int &aCount, double &aLat, double &aLon);
```

### FitBounds

Centers and zooms the view to show an area.

```pascal
procedure FitBounds(aNorthLat, aWestLon, aSouthLat, aEastLon: Double; aPaddingPx: Integer = 20);
```

```cpp
void __fastcall FitBounds(double aNorthLat, double aWestLon, double aSouthLat, double aEastLon, int aPaddingPx = 20);
```

### FitToMarkers

Centers and zooms the view to show every marker.

```pascal
procedure FitToMarkers(aPaddingPx: Integer = 20);
```

```cpp
void __fastcall FitToMarkers(int aPaddingPx = 20);
```

### FitToPolyline

Centers and zooms the view to show a polyline, for example a route.

```pascal
procedure FitToPolyline(aPolyline: TsgcMapPolyline; aPaddingPx: Integer = 20);
```

```cpp
void __fastcall FitToPolyline(TsgcMapPolyline * aPolyline, int aPaddingPx = 20);
```

### ShowPopup

Opens or closes the popup of a marker.

```pascal
procedure ShowPopup(aMarker: TsgcMapMarker);
```

```cpp
void __fastcall ShowPopup(TsgcMapMarker * aMarker);
```

### HidePopup

Opens or closes the popup of a marker.

```pascal
procedure HidePopup;
```

```cpp
void __fastcall HidePopup();
```

### RenderToBitmap

Draws the current view into a bitmap.

```pascal
procedure RenderToBitmap(aBitmap: TBitmap; aIncludeControls: Boolean = False);
```

```cpp
void __fastcall RenderToBitmap(TBitmap * aBitmap, bool aIncludeControls = False);
```

### SaveToBMP

Renders the view at the given size into a PNG or BMP file. Works with no parent window.

```pascal
procedure SaveToBMP(const aFileName: string; aWidth, aHeight: Integer; aIncludeControls: Boolean = False);
```

```cpp
void __fastcall SaveToBMP(const UnicodeString aFileName, int aWidth, int aHeight, bool aIncludeControls = False);
```

### SaveToPNG

Renders the view at the given size into a PNG or BMP file. Works with no parent window.

```pascal
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aIncludeControls: Boolean = False);
```

```cpp
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth, int aHeight, bool aIncludeControls = False);
```

### CreatePrintSource

Returns a new page source (TsgcMapPrintSource) with the current content of the map, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it.

```pascal
function CreatePrintSource: TsgcUIPageSource;
```

```cpp
TsgcUIPageSource * __fastcall CreatePrintSource();
```

### DrawTo

Draws the current view as the print source does (the map at the size of the control, without the zoom buttons, the layer switcher and the compass, missing tiles waited for) scaled into the rectangle aLeft, aTop, aWidth, aHeight of aCanvas. aCanvas is any TsgcUICanvas (raster, SVG or PDF), and the map is never mirrored. Nothing is drawn when aCanvas is nil or the rectangle is empty. The dashboard map tile uses it to print and to export the map. See Printing.

```pascal
procedure DrawTo(aCanvas: TsgcUICanvas; aLeft, aTop, aWidth, aHeight: Double);
```

```cpp
void __fastcall DrawTo(TsgcUICanvas * aCanvas, double aLeft, double aTop, double aWidth, double aHeight);
```

### Print

Prints the map. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing.

```pascal
procedure Print(aShowDialog: Boolean = True);
```

```cpp
void __fastcall Print(bool aShowDialog = True);
```

### ShowPrintPreview

Shows the modal print preview of the map and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview.

```pascal
function ShowPrintPreview: Boolean;
```

```cpp
bool __fastcall ShowPrintPreview();
```

### ExportToPDF

Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export.

```pascal
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
```

```cpp
void __fastcall ExportToPDF(const UnicodeString aFileName);
void __fastcall ExportToPDF(TStream * aStream);
```

