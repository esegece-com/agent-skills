# TsgcFMXMap

kind: class
unit: sgcMaps_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Canvas: TCanvas (read-only)` | `TCanvas` |
| `DrawnClusterCount: Integer (read-only)` | `Integer` |
| `DrawnMarkerCount: Integer (read-only)` | `Integer` |
| `ActivePopupMarker: TsgcMapMarker (read-only)` | [TsgcMapMarker](./TsgcMapMarker.md) |
| `LastRenderMissingTiles: Integer (read-only)` | `Integer` |
| `DrawnLabelCount: Integer (read-only)` | `Integer` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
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
| `CanFocus` |  |
| `ClipChildren: Boolean` | `Boolean` |
| `ClipParent: Boolean` | `Boolean` |
| `Cursor: TCursor` | `TCursor` |
| `Enabled: Boolean` | `Boolean` |
| `Locked: Boolean` | `Boolean` |
| `Height` |  |
| `HitTest` |  |
| `Padding` |  |
| `Opacity` |  |
| `Margins` |  |
| `PopupMenu` |  |
| `Position` |  |
| `Size` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Width` |  |
| `Hint: string` | `string` |
| `ParentShowHint: Boolean` | `Boolean` |
| `ShowHint: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnMarkerClick: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) |
| `OnMapClick: TsgcMapClickEvent` | [TsgcMapClickEvent](./TsgcMapClickEvent.md) |
| `OnZoomChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnTileError: TsgcMapTileErrorEvent` | [TsgcMapTileErrorEvent](./TsgcMapTileErrorEvent.md) |
| `OnMarkerDragStart: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) |
| `OnMarkerDrag: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) |
| `OnMarkerDragEnd: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](./TsgcMapMarkerClickEvent.md) |
| `OnShapeEdited: TsgcMapShapeEditedEvent` | [TsgcMapShapeEditedEvent](./TsgcMapShapeEditedEvent.md) |
| `OnLayerChanged: TsgcMapLayerChangedEvent` | [TsgcMapLayerChangedEvent](./TsgcMapLayerChangedEvent.md) |
| `OnClusterClick: TsgcMapClusterClickEvent` | [TsgcMapClusterClickEvent](./TsgcMapClusterClickEvent.md) |
| `OnBearingChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` |
| `OnPainting` |  |
| `OnPaint` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |
| `OnResized` |  |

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

