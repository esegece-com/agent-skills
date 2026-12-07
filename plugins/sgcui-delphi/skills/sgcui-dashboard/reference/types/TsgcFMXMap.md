# TsgcFMXMap

kind: class
unit: sgcMaps_FMX

## Overview

**Unit:** sgcMaps_FMX

The FireMonkey map control, available from Delphi XE6 on Windows and from Delphi 10.4 on macOS, iOS and Android (see Platforms). It descends from the FireMonkey TControl and shares the map model with TsgcVCLMap: the same Layers, Markers, Polylines, Polygons, Rectangles, Circles, Labels, Heatmaps, Options and MarkerOptions, the same methods and the same events.

### Differences from TsgcVCLMap

- Touch input: one finger pans, a pinch zooms and, with **Options.RotationEnabled**, two fingers rotate the map.
- **MarkerAtScreen** and **ClusterAtScreen** take Single coordinates, the coordinate type of FireMonkey.
- **RenderToBitmap** takes an FMX TBitmap, and the control publishes **HitTest** (True by default).
- On mobile platforms the application folder is read only: put the layer **CacheFolder** in a writable folder such as TPath.GetCachePath, and save snapshots to TPath.GetDocumentsPath.

### Example: Setting up the map

An OnCreate handler that adds an OpenStreetMap layer with its cache in the cache folder of the application, turns on rotation and clustering, and saves a snapshot to the documents folder.

```pascal
procedure TForm1.FormCreate(Sender: TObject);
var
  oLayer: TsgcMapLayer;
begin
  oLayer := sgcFMXMap1.Layers.Add;
  oLayer.Name := 'OpenStreetMap';
  oLayer.Provider := mtpOpenStreetMap;
  sgcMapApplyProvider(oLayer);
  // on mobile, keep the tile cache in the cache folder of the application
  oLayer.CacheFolder := TPath.Combine(TPath.GetCachePath, 'tile_cache');

  sgcFMXMap1.SetCenter(41.3874, 2.1686);
  sgcFMXMap1.Zoom := 13;
  // two finger rotation and marker clustering
  sgcFMXMap1.Options.RotationEnabled := True;
  sgcFMXMap1.MarkerOptions.Clustering.Enabled := True;
  sgcFMXMap1.AddMarker(41.4036, 2.1744, 'Sagrada Familia');
  sgcFMXMap1.OnMarkerClick := sgcFMXMap1MarkerClick;
end;

procedure TForm1.sgcFMXMap1MarkerClick(Sender: TObject; aMarker: TsgcMapMarker);
begin
  sgcFMXMap1.ShowPopup(aMarker);
end;

procedure TForm1.btnSnapshotClick(Sender: TObject);
begin
  sgcFMXMap1.SaveToPNG(TPath.Combine(TPath.GetDocumentsPath, 'map.png'),
    1024, 768);
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Canvas: TCanvas (read-only)` | `TCanvas` | The FireMonkey canvas of the control. Read only. |
| `DrawnClusterCount: Integer (read-only)` | `Integer` | Clusters drawn in the last paint. Read only. |
| `DrawnMarkerCount: Integer (read-only)` | `Integer` | Markers drawn in the last paint. Read only. |
| `ActivePopupMarker: TsgcMapMarker (read-only)` | [TsgcMapMarker](./TsgcMapMarker.md) | The marker whose popup is open, or nil. Read only. |
| `LastRenderMissingTiles: Integer (read-only)` | `Integer` | Tiles that were not available yet in the last paint. Read only. |
| `DrawnLabelCount: Integer (read-only)` | `Integer` | Labels drawn in the last paint. Read only. |
| `AccessibleName: string` | `string` |  |
| `AccessibleDescription: string` | `string` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |  |
| `ParentBiDiMode: Boolean` | `Boolean` |  |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | The theme of the controls drawn over the map. utDefault follows the application theme. See Theme in TsgcVCLMap. |
| `CenterLatitude: Double` | `Double` | Latitude of the center of the view, in decimal degrees (WGS 84). |
| `CenterLongitude: Double` | `Double` | Longitude of the center of the view, in decimal degrees (WGS 84). |
| `Zoom: Integer` | `Integer` | Zoom level, limited by Options.MinZoom and Options.MaxZoom. |
| `Layers: TsgcMapLayers` | [TsgcMapLayers](./TsgcMapLayers.md) | Tile layers, drawn in collection order. See the layer properties below. |
| `Markers: TsgcMapMarkers` | [TsgcMapMarkers](./TsgcMapMarkers.md) | The overlays, as in TsgcVCLMap. |
| `Options: TsgcMapOptions` | [TsgcMapOptions](./TsgcMapOptions.md) | View, marker and clustering options, as in TsgcVCLMap. |
| `MarkerOptions: TsgcMapMarkerOptions` | [TsgcMapMarkerOptions](./TsgcMapMarkerOptions.md) | View, marker and clustering options, as in TsgcVCLMap. |
| `Polylines: TsgcMapPolylines` | [TsgcMapPolylines](./TsgcMapPolylines.md) | The overlays, as in TsgcVCLMap. |
| `Polygons: TsgcMapPolygons` | [TsgcMapPolygons](./TsgcMapPolygons.md) | The overlays, as in TsgcVCLMap. |
| `Circles: TsgcMapCircles` | [TsgcMapCircles](./TsgcMapCircles.md) | The overlays, as in TsgcVCLMap. |
| `Labels: TsgcMapLabels` | [TsgcMapLabels](./TsgcMapLabels.md) | The overlays, as in TsgcVCLMap. |
| `Rectangles: TsgcMapRectangles` | [TsgcMapRectangles](./TsgcMapRectangles.md) | The overlays, as in TsgcVCLMap. |
| `Heatmaps: TsgcMapHeatmaps` | [TsgcMapHeatmaps](./TsgcMapHeatmaps.md) | The overlays, as in TsgcVCLMap. |
| `Align` |  |  |
| `Anchors: TAnchors` | `TAnchors` |  |
| `CanFocus` |  |  |
| `ClipChildren: Boolean` | `Boolean` |  |
| `ClipParent: Boolean` | `Boolean` |  |
| `Cursor: TCursor` | `TCursor` |  |
| `Enabled: Boolean` | `Boolean` |  |
| `Locked: Boolean` | `Boolean` |  |
| `Height` |  |  |
| `HitTest` |  |  |
| `Padding` |  |  |
| `Opacity` |  |  |
| `Margins` |  |  |
| `PopupMenu` |  |  |
| `Position` |  |  |
| `Size` |  |  |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `TabStop: Boolean` | `Boolean` |  |
| `Visible: Boolean` | `Boolean` |  |
| `Width` |  |  |
| `Hint: string` | `string` |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `ShowHint: Boolean` | `Boolean` |  |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnMarkerClick: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) | A click on a marker. |
| `OnMapClick: TsgcMapClickEvent` | [TsgcMapClickEvent](./TsgcMapClickEvent.md) | A click on the map, with its latitude and longitude. |
| `OnZoomChanged: TNotifyEvent` | `TNotifyEvent` | The zoom level changed. |
| `OnTileError: TsgcMapTileErrorEvent` | [TsgcMapTileErrorEvent](./TsgcMapTileErrorEvent.md) | A tile could not be loaded, with the layer, the tile coordinates and the error. |
| `OnMarkerDragStart: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) | The user drags a marker whose Draggable property is True. |
| `OnMarkerDrag: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) | The user drags a marker whose Draggable property is True. |
| `OnMarkerDragEnd: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) | The user drags a marker whose Draggable property is True. |
| `OnShapeEdited: TsgcMapShapeEditedEvent` | [TsgcMapShapeEditedEvent](./TsgcMapShapeEditedEvent.md) | The user moved a vertex of an editable polyline, polygon or rectangle. |
| `OnLayerChanged: TsgcMapLayerChangedEvent` | [TsgcMapLayerChangedEvent](./TsgcMapLayerChangedEvent.md) | The user picked another layer in the layer switcher. |
| `OnClusterClick: TsgcMapClusterClickEvent` | [TsgcMapClusterClickEvent](./TsgcMapClusterClickEvent.md) | A click on a cluster, with its size and position. Set aHandled to True to handle the click yourself. |
| `OnBearingChanged: TNotifyEvent` | `TNotifyEvent` | The map was rotated. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |  |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` |  |
| `OnPainting` |  |  |
| `OnPaint` |  |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |  |
| `OnResized` |  |  |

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
function MarkerAtScreen(aX, aY: Single): TsgcMapMarker;
function AddLabel(aLat, aLon: Double; const aText: string): TsgcMapLabel;
function AddRectangle(aNorthLat, aWestLon, aSouthLat, aEastLon: Double): TsgcMapRectangle;
procedure SetLayerVisible(aIndex: Integer; aVisible: Boolean);
function AttributionText: string;
function ClusterAtScreen(aX, aY: Single; out aCount: Integer; out aLat, aLon: Double): Boolean;
procedure FitBounds(aNorthLat, aWestLon, aSouthLat, aEastLon: Double; aPaddingPx: Integer = 20);
procedure FitToMarkers(aPaddingPx: Integer = 20);
procedure FitToPolyline(aPolyline: TsgcMapPolyline; aPaddingPx: Integer = 20);
procedure ShowPopup(aMarker: TsgcMapMarker);
procedure HidePopup;
procedure RenderToBitmap(aBitmap: TBitmap; aIncludeControls: Boolean = False);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aIncludeControls: Boolean = False);
procedure SaveToBMP(const aFileName: string; aWidth, aHeight: Integer; aIncludeControls: Boolean = False);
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
| `SaveToPNG` | Renders the view at the given size into a PNG or BMP file. Works with no parent window. |
| `SaveToBMP` | Renders the view at the given size into a PNG or BMP file. Works with no parent window. |
| `CreatePrintSource` | Returns a new page source (TsgcMapPrintSource) with the current content of the map, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `DrawTo` | Draws the current view as the print source does (the map at the size of the control, without the zoom buttons, the layer switcher and the compass, missing tiles waited for) scaled into the rectangle aLeft, aTop, aWidth, aHeight of aCanvas. aCanvas is any TsgcUICanvas (raster, SVG or PDF), and the map is never mirrored. Nothing is drawn when aCanvas is nil or the rectangle is empty. The dashboard map tile uses it to print and to export the map. See Printing. |
| `Print` | Prints the map on Windows and macOS. True shows the print dialog first, False prints on the active printer. Raises EsgcUIPrint on iOS and Android. See Printing. |
| `ShowPrintPreview` | Shows the print preview of the map: modal on Windows and macOS, not modal on iOS and Android. Returns True. On Windows and macOS, page setup changes made in it are kept in PrintSettings. See Print Preview. |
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
function MarkerAtScreen(aX, aY: Single): TsgcMapMarker;
```

```cpp
TsgcMapMarker * __fastcall MarkerAtScreen(float aX, float aY);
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
function ClusterAtScreen(aX, aY: Single; out aCount: Integer; out aLat, aLon: Double): Boolean;
```

```cpp
bool __fastcall ClusterAtScreen(float aX, float aY, int &aCount, double &aLat, double &aLon);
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

### SaveToPNG

Renders the view at the given size into a PNG or BMP file. Works with no parent window.

```pascal
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aIncludeControls: Boolean = False);
```

```cpp
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth, int aHeight, bool aIncludeControls = False);
```

### SaveToBMP

Renders the view at the given size into a PNG or BMP file. Works with no parent window.

```pascal
procedure SaveToBMP(const aFileName: string; aWidth, aHeight: Integer; aIncludeControls: Boolean = False);
```

```cpp
void __fastcall SaveToBMP(const UnicodeString aFileName, int aWidth, int aHeight, bool aIncludeControls = False);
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

Prints the map on Windows and macOS. True shows the print dialog first, False prints on the active printer. Raises EsgcUIPrint on iOS and Android. See Printing.

```pascal
procedure Print(aShowDialog: Boolean = True);
```

```cpp
void __fastcall Print(bool aShowDialog = True);
```

### ShowPrintPreview

Shows the print preview of the map: modal on Windows and macOS, not modal on iOS and Android. Returns True. On Windows and macOS, page setup changes made in it are kept in PrintSettings. See Print Preview.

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

