# TsgcHTMLComponent_Map

unit: sgcHTML_Component_Map
Edition: All-Access

Add `sgcHTML_Component_Map` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Markers: TsgcHTMLMapMarkers` | [TsgcHTMLMapMarkers](../types/TsgcHTMLMapMarkers.md) | `__property TsgcHTMLMapMarkers * Markers;` |
| `MapID: string` | `string` | `__property UnicodeString MapID;` |
| `CSSHeight: string` | `string` | `__property UnicodeString CSSHeight;` |
| `CenterLatitude: Double` | `Double` | `__property double CenterLatitude;` |
| `CenterLongitude: Double` | `Double` | `__property double CenterLongitude;` |
| `Zoom: Integer` | `Integer` | `__property int Zoom;` |
| `TileProvider: TsgcHTMLMapTileProvider` | [TsgcHTMLMapTileProvider](../types/TsgcHTMLMapTileProvider.md) | `__property TsgcHTMLMapTileProvider TileProvider;` |
| `Clustering: Boolean` | `Boolean` | `__property bool Clustering;` |
| `ClusterRadius: Integer` | `Integer` | `__property int ClusterRadius;` |
| `LeafletJSPath: string` | `string` | `__property UnicodeString LeafletJSPath;` |
| `LeafletCSSPath: string` | `string` | `__property UnicodeString LeafletCSSPath;` |
| `LeafletIconsPath: string` | `string` | `__property UnicodeString LeafletIconsPath;` |
| `MarkerClusterJSPath: string` | `string` | `__property UnicodeString MarkerClusterJSPath;` |
| `MarkerClusterCSSPath: string` | `string` | `__property UnicodeString MarkerClusterCSSPath;` |
| `MarkerClusterDefaultCSSPath: string` | `string` | `__property UnicodeString MarkerClusterDefaultCSSPath;` |
| `GeoJSONLayers: TsgcHTMLMapGeoJSONLayers` | [TsgcHTMLMapGeoJSONLayers](../types/TsgcHTMLMapGeoJSONLayers.md) | `__property TsgcHTMLMapGeoJSONLayers * GeoJSONLayers;` |
| `TileURL: string` | `string` | `__property UnicodeString TileURL;` |
| `TileAttribution: string` | `string` | `__property UnicodeString TileAttribution;` |
| `TileSubdomains: string` | `string` | `__property UnicodeString TileSubdomains;` |
| `MinZoom: Integer` | `Integer` | `__property int MinZoom;` |
| `MaxZoom: Integer` | `Integer` | `__property int MaxZoom;` |
| `LiveMarkers: Boolean` | `Boolean` | `__property bool LiveMarkers;` |
| `HTML: string (read-only)` | `string` | `__property UnicodeString HTML /* read-only */;` |
| `ColumnWidthSet: Boolean (read-only)` | `Boolean` | `__property bool ColumnWidthSet /* read-only */;` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](../types/TsgcHTMLPageBuilder.md) | `__property TsgcHTMLPageBuilder * PageBuilder;` |
| `Section: string` | `string` | `__property UnicodeString Section;` |
| `SectionTitle: string` | `string` | `__property UnicodeString SectionTitle;` |
| `SectionOrder: Integer` | `Integer` | `__property int SectionOrder;` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](../types/TsgcHTMLColWidth.md) | `__property TsgcHTMLColWidth ColumnWidth;` |
| `RowGroup: Integer` | `Integer` | `__property int RowGroup;` |
| `ComponentVisible: Boolean` | `Boolean` | `__property bool ComponentVisible;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `DataAutoRefresh: Boolean` | `Boolean` | `__property bool DataAutoRefresh;` |
| `HTMXEngine: TComponent` | `TComponent` | `__property TComponent * HTMXEngine;` |
| `ElementID: string` | `string` | `__property UnicodeString ElementID;` |
| `CSSClass: string` | `string` | `__property UnicodeString CSSClass;` |
| `Style: string` | `string` | `__property UnicodeString Style;` |
| `Attributes: string` | `string` | `__property UnicodeString Attributes;` |
| `Slot: string` | `string` | `__property UnicodeString Slot;` |
| `AriaLabel: string` | `string` | `__property UnicodeString AriaLabel;` |
| `AriaRole: string` | `string` | `__property UnicodeString AriaRole;` |
| `AriaDescribedBy: string` | `string` | `__property UnicodeString AriaDescribedBy;` |
| `Left` |  | `__property Left;` |
| `Top` |  | `__property Top;` |
| `Width` |  | `__property Width;` |
| `Height` |  | `__property Height;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
procedure AddMarker(aLat, aLng: Double; const aPopup: string = ''; const aTooltip: string = '');
procedure LoadFromDataSet(aDataSet: TDataSet; const aLatField, aLngField, aTitleField: string; const aPopupField: string = ''; const aIDField: string = '');
function GetMarkerMoveFragmentHTML(const aMarkerID: string; aLatitude, aLongitude: Double): string;
function GetMarkerAddFragmentHTML(aMarker: TsgcHTMLMapMarker): string;
function GetMarkerRemoveFragmentHTML(const aMarkerID: string): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
void __fastcall AddMarker(double aLat, double aLng, const UnicodeString aPopup = '', const UnicodeString aTooltip = '');
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aLatField, const UnicodeString aLngField, const UnicodeString aTitleField, const UnicodeString aPopupField = '', const UnicodeString aIDField = '');
UnicodeString __fastcall GetMarkerMoveFragmentHTML(const UnicodeString aMarkerID, double aLatitude, double aLongitude);
UnicodeString __fastcall GetMarkerAddFragmentHTML(TsgcHTMLMapMarker * aMarker);
UnicodeString __fastcall GetMarkerRemoveFragmentHTML(const UnicodeString aMarkerID);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

