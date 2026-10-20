# TsgcMapRouteCalculator

unit: sgcMaps_RouteCalculator

Add `sgcMaps_RouteCalculator` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Waypoints[Index: Integer]: TsgcMapCoord (read-only)` | [TsgcMapCoord](../types/TsgcMapCoord.md) | `__property TsgcMapCoord Waypoints[Index: Integer] /* read-only */;` |
| `WaypointMarkers[Index: Integer]: TsgcMapMarker (read-only)` | [TsgcMapMarker](../types/TsgcMapMarker.md) | `__property TsgcMapMarker * WaypointMarkers[Index: Integer] /* read-only */;` |
| `Route: TsgcMapRoute (read-only)` | [TsgcMapRoute](../types/TsgcMapRoute.md) | `__property TsgcMapRoute * Route /* read-only */;` |
| `RoutePolyline: TsgcMapPolyline (read-only)` | [TsgcMapPolyline](../types/TsgcMapPolyline.md) | `__property TsgcMapPolyline * RoutePolyline /* read-only */;` |
| `Routes: TsgcMapRoutes (read-only)` | [TsgcMapRoutes](../types/TsgcMapRoutes.md) | `__property TsgcMapRoutes * Routes /* read-only */;` |
| `Markers: TsgcMapMarkers` | [TsgcMapMarkers](../types/TsgcMapMarkers.md) | `__property TsgcMapMarkers * Markers;` |
| `Polylines: TsgcMapPolylines` | [TsgcMapPolylines](../types/TsgcMapPolylines.md) | `__property TsgcMapPolylines * Polylines;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `AutoCalculate: Boolean` | `Boolean` | `__property bool AutoCalculate;` |
| `MarkerTagBase: Integer` | `Integer` | `__property int MarkerTagBase;` |
| `RouteColor: TColor` | `TColor` | `__property TColor RouteColor;` |
| `RouteWidth: Integer` | `Integer` | `__property int RouteWidth;` |
| `WaypointColor: TColor` | `TColor` | `__property TColor WaypointColor;` |
| `ShowAlternatives: Boolean` | `Boolean` | `__property bool ShowAlternatives;` |
| `Directions: TsgcMapDirections` | [TsgcMapDirections](../types/TsgcMapDirections.md) | `__property TsgcMapDirections * Directions;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnCalculateRoute: TsgcMapCalculateRouteEvent` | [TsgcMapCalculateRouteEvent](../types/TsgcMapCalculateRouteEvent.md) | `__property TsgcMapCalculateRouteEvent OnCalculateRoute;` |
| `OnRouteCalculated: TsgcMapRouteCalculatedEvent` | [TsgcMapRouteCalculatedEvent](../types/TsgcMapRouteCalculatedEvent.md) | `__property TsgcMapRouteCalculatedEvent OnRouteCalculated;` |
| `OnWaypointsChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnWaypointsChanged;` |
| `OnError: TsgcMapRouteCalculatorErrorEvent` | [TsgcMapRouteCalculatorErrorEvent](../types/TsgcMapRouteCalculatorErrorEvent.md) | `__property TsgcMapRouteCalculatorErrorEvent OnError;` |

## Methods

Delphi

```pascal
function AddWaypoint(aLat, aLon: Double): Integer;
procedure InsertWaypoint(aIndex: Integer; aLat, aLon: Double);
procedure MoveWaypoint(aIndex: Integer; aLat, aLon: Double);
procedure RemoveWaypoint(aIndex: Integer);
procedure ClearWaypoints;
function WaypointCount: Integer;
function AddWaypointNearestSegment(aLat, aLon: Double): Integer;
function Calculate: Boolean;
procedure CalculateAsync;
procedure SelectRoute(aIndex: Integer);
```

C++Builder

```cpp
int __fastcall AddWaypoint(double aLat, double aLon);
void __fastcall InsertWaypoint(int aIndex, double aLat, double aLon);
void __fastcall MoveWaypoint(int aIndex, double aLat, double aLon);
void __fastcall RemoveWaypoint(int aIndex);
void __fastcall ClearWaypoints();
int __fastcall WaypointCount();
int __fastcall AddWaypointNearestSegment(double aLat, double aLon);
bool __fastcall Calculate();
void __fastcall CalculateAsync();
void __fastcall SelectRoute(int aIndex);
```

