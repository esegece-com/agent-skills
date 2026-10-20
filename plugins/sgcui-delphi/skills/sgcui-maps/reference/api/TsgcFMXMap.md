# TsgcFMXMap

unit: sgcMaps_FMX

Add `sgcMaps_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Canvas: TCanvas (read-only)` | `TCanvas` | `__property TCanvas * Canvas /* read-only */;` |
| `DrawnClusterCount: Integer (read-only)` | `Integer` | `__property int DrawnClusterCount /* read-only */;` |
| `DrawnMarkerCount: Integer (read-only)` | `Integer` | `__property int DrawnMarkerCount /* read-only */;` |
| `ActivePopupMarker: TsgcMapMarker (read-only)` | [TsgcMapMarker](../types/TsgcMapMarker.md) | `__property TsgcMapMarker * ActivePopupMarker /* read-only */;` |
| `LastRenderMissingTiles: Integer (read-only)` | `Integer` | `__property int LastRenderMissingTiles /* read-only */;` |
| `DrawnLabelCount: Integer (read-only)` | `Integer` | `__property int DrawnLabelCount /* read-only */;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | `__property TsgcUIPageSettings * PrintSettings;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `CenterLatitude: Double` | `Double` | `__property double CenterLatitude;` |
| `CenterLongitude: Double` | `Double` | `__property double CenterLongitude;` |
| `Zoom: Integer` | `Integer` | `__property int Zoom;` |
| `Layers: TsgcMapLayers` | [TsgcMapLayers](../types/TsgcMapLayers.md) | `__property TsgcMapLayers * Layers;` |
| `Markers: TsgcMapMarkers` | [TsgcMapMarkers](../types/TsgcMapMarkers.md) | `__property TsgcMapMarkers * Markers;` |
| `Options: TsgcMapOptions` | [TsgcMapOptions](../types/TsgcMapOptions.md) | `__property TsgcMapOptions * Options;` |
| `MarkerOptions: TsgcMapMarkerOptions` | [TsgcMapMarkerOptions](../types/TsgcMapMarkerOptions.md) | `__property TsgcMapMarkerOptions * MarkerOptions;` |
| `Polylines: TsgcMapPolylines` | [TsgcMapPolylines](../types/TsgcMapPolylines.md) | `__property TsgcMapPolylines * Polylines;` |
| `Polygons: TsgcMapPolygons` | [TsgcMapPolygons](../types/TsgcMapPolygons.md) | `__property TsgcMapPolygons * Polygons;` |
| `Circles: TsgcMapCircles` | [TsgcMapCircles](../types/TsgcMapCircles.md) | `__property TsgcMapCircles * Circles;` |
| `Labels: TsgcMapLabels` | [TsgcMapLabels](../types/TsgcMapLabels.md) | `__property TsgcMapLabels * Labels;` |
| `Rectangles: TsgcMapRectangles` | [TsgcMapRectangles](../types/TsgcMapRectangles.md) | `__property TsgcMapRectangles * Rectangles;` |
| `Heatmaps: TsgcMapHeatmaps` | [TsgcMapHeatmaps](../types/TsgcMapHeatmaps.md) | `__property TsgcMapHeatmaps * Heatmaps;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `CanFocus` |  | `__property CanFocus;` |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |
| `Height` |  | `__property Height;` |
| `HitTest` |  | `__property HitTest;` |
| `Padding` |  | `__property Padding;` |
| `Opacity` |  | `__property Opacity;` |
| `Margins` |  | `__property Margins;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnMarkerClick: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](../types/TsgcMapMarkerClickEvent.md) | `__property TsgcMapMarkerClickEvent OnMarkerClick;` |
| `OnMapClick: TsgcMapClickEvent` | [TsgcMapClickEvent](../types/TsgcMapClickEvent.md) | `__property TsgcMapClickEvent OnMapClick;` |
| `OnZoomChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnZoomChanged;` |
| `OnTileError: TsgcMapTileErrorEvent` | [TsgcMapTileErrorEvent](../types/TsgcMapTileErrorEvent.md) | `__property TsgcMapTileErrorEvent OnTileError;` |
| `OnMarkerDragStart: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](../types/TsgcMapMarkerClickEvent.md) | `__property TsgcMapMarkerClickEvent OnMarkerDragStart;` |
| `OnMarkerDrag: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](../types/TsgcMapMarkerClickEvent.md) | `__property TsgcMapMarkerClickEvent OnMarkerDrag;` |
| `OnMarkerDragEnd: TsgcMapMarkerClickEvent` | [TsgcMapMarkerClickEvent](../types/TsgcMapMarkerClickEvent.md) | `__property TsgcMapMarkerClickEvent OnMarkerDragEnd;` |
| `OnShapeEdited: TsgcMapShapeEditedEvent` | [TsgcMapShapeEditedEvent](../types/TsgcMapShapeEditedEvent.md) | `__property TsgcMapShapeEditedEvent OnShapeEdited;` |
| `OnLayerChanged: TsgcMapLayerChangedEvent` | [TsgcMapLayerChangedEvent](../types/TsgcMapLayerChangedEvent.md) | `__property TsgcMapLayerChangedEvent OnLayerChanged;` |
| `OnClusterClick: TsgcMapClusterClickEvent` | [TsgcMapClusterClickEvent](../types/TsgcMapClusterClickEvent.md) | `__property TsgcMapClusterClickEvent OnClusterClick;` |
| `OnBearingChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBearingChanged;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |
| `OnPainting` |  | `__property OnPainting;` |
| `OnPaint` |  | `__property OnPaint;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnResized` |  | `__property OnResized;` |

## Methods

Delphi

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
function AddRectangle(aNorthLat, aWestLon, aSouthLat, aEastLon: Double) : TsgcMapRectangle;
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
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall SetCenter(double aLat, double aLon);
void __fastcall ZoomIn();
void __fastcall ZoomOut();
void __fastcall AddMarker(double aLat, double aLon, const UnicodeString aPopup = '', const UnicodeString aTooltip = '');
void __fastcall ClearMarkers();
TsgcMapPolyline * __fastcall AddPolyline();
TsgcMapPolygon * __fastcall AddPolygon();
TsgcMapCircle * __fastcall AddCircle(double aLat, double aLon, double aRadiusMeters);
void __fastcall RefreshTiles();
TsgcMapMarker * __fastcall MarkerAtScreen(float aX, float aY);
TsgcMapLabel * __fastcall AddLabel(double aLat, double aLon, const UnicodeString aText);
TsgcMapRectangle * __fastcall AddRectangle(double aNorthLat, double aWestLon, double aSouthLat, double aEastLon);
void __fastcall SetLayerVisible(int aIndex, bool aVisible);
UnicodeString __fastcall AttributionText();
bool __fastcall ClusterAtScreen(float aX, float aY, int &aCount, double &aLat, double &aLon);
void __fastcall FitBounds(double aNorthLat, double aWestLon, double aSouthLat, double aEastLon, int aPaddingPx = 20);
void __fastcall FitToMarkers(int aPaddingPx = 20);
void __fastcall FitToPolyline(TsgcMapPolyline * aPolyline, int aPaddingPx = 20);
void __fastcall ShowPopup(TsgcMapMarker * aMarker);
void __fastcall HidePopup();
void __fastcall RenderToBitmap(TBitmap * aBitmap, bool aIncludeControls = False);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth, int aHeight, bool aIncludeControls = False);
void __fastcall SaveToBMP(const UnicodeString aFileName, int aWidth, int aHeight, bool aIncludeControls = False);
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
void __fastcall ExportToPDF(const UnicodeString aFileName);
TsgcUIAccElement * __fastcall GetAccRoot();
```

