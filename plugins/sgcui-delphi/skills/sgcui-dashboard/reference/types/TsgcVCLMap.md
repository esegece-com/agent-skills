# TsgcVCLMap

kind: class
unit: sgcMaps_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `DrawnClusterCount: Integer (read-only)` | `Integer` |
| `DrawnMarkerCount: Integer (read-only)` | `Integer` |
| `ActivePopupMarker: TsgcMapMarker (read-only)` | [TsgcMapMarker](./TsgcMapMarker.md) |
| `LastRenderMissingTiles: Integer (read-only)` | `Integer` |
| `DrawnLabelCount: Integer (read-only)` | `Integer` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `CenterLatitude: Double` | `Double` |
| `CenterLongitude: Double` | `Double` |
| `Zoom: Integer` | `Integer` |
| `Layers: TsgcMapLayers` | [TsgcMapLayers](./TsgcMapLayers.md) |
| `Markers: TsgcMapMarkers` | [TsgcMapMarkers](./TsgcMapMarkers.md) |
| `Options: TsgcMapOptions` | [TsgcMapOptions](./TsgcMapOptions.md) |
| `MarkerOptions: TsgcMapMarkerOptions` | [TsgcMapMarkerOptions](./TsgcMapMarkerOptions.md) |
| `Polylines: TsgcMapPolylines` | [TsgcMapPolylines](./TsgcMapPolylines.md) |
| `Polygons: TsgcMapPolygons` | [TsgcMapPolygons](./TsgcMapPolygons.md) |
| `Circles: TsgcMapCircles` | [TsgcMapCircles](./TsgcMapCircles.md) |
| `Labels: TsgcMapLabels` | [TsgcMapLabels](./TsgcMapLabels.md) |
| `Rectangles: TsgcMapRectangles` | [TsgcMapRectangles](./TsgcMapRectangles.md) |
| `Heatmaps: TsgcMapHeatmaps` | [TsgcMapHeatmaps](./TsgcMapHeatmaps.md) |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Color` |  |
| `Font: TFont` | `TFont` |
| `Visible: Boolean` | `Boolean` |
| `PopupMenu` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnMarkerClick: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) |
| `OnMarkerDragStart: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) |
| `OnMarkerDrag: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) |
| `OnMarkerDragEnd: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) |
| `OnShapeEdited: TsgcMapShapeEditedEvent` | [TsgcMapShapeEditedEvent](./TsgcMapShapeEditedEvent.md) |
| `OnLayerChanged: TsgcMapLayerChangedEvent` | [TsgcMapLayerChangedEvent](./TsgcMapLayerChangedEvent.md) |
| `OnClusterClick: TsgcMapClusterClickEvent` | [TsgcMapClusterClickEvent](./TsgcMapClusterClickEvent.md) |
| `OnBearingChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnMapClick: TsgcMapClickEvent` | [TsgcMapClickEvent](./TsgcMapClickEvent.md) |
| `OnZoomChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnTileError: TsgcMapTileErrorEvent` | [TsgcMapTileErrorEvent](./TsgcMapTileErrorEvent.md) |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |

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

