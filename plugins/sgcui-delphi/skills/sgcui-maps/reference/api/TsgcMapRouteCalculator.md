# TsgcMapRouteCalculator

unit: sgcMaps_RouteCalculator

Add `sgcMaps_RouteCalculator` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_RouteCalculator

Interactive route editing on a map. The waypoints are draggable markers in **Markers** and the route is a polyline in **Polylines**; point both at the collections of a map control. Dragging a waypoint, adding one or removing one recalculates the route when **AutoCalculate** is True. Needs Delphi XE2 or later; the Directions property needs Delphi XE8.

The route engine is the **OnCalculateRoute** event, where any engine can fill the route (for example TsgcMapOfflineRouter), or, when the event does not handle it, the online TsgcMapDirections assigned to **Directions**.

Waypoint markers get Tag = MarkerTagBase + index and the route polyline Tag = MarkerTagBase. With ShowAlternatives the alternative routes are drawn as thinner grey polylines with Tag = MarkerTagBase + 1.

### Example: Building a route by clicking on the map

```pascal
procedure TForm1.SetupRouteCalculator;
begin
  // the calculator draws on the collections of the map
  sgcMapRouteCalculator1.Markers := sgcVCLMap1.Markers;
  sgcMapRouteCalculator1.Polylines := sgcVCLMap1.Polylines;
  sgcMapRouteCalculator1.Directions := sgcMapDirections1;
  sgcMapRouteCalculator1.AutoCalculate := True;
  sgcMapRouteCalculator1.OnRouteCalculated :=
    sgcMapRouteCalculator1RouteCalculated;
  sgcVCLMap1.OnMapClick := MapClickAddWaypoint;
end;

procedure TForm1.MapClickAddWaypoint(Sender: TObject; aLat, aLon: Double);
begin
  sgcMapRouteCalculator1.AddWaypoint(aLat, aLon);
end;

procedure TForm1.sgcMapRouteCalculator1RouteCalculated(Sender: TObject;
  aRoute: TsgcMapRoute);
begin
  memoLog.Lines.Add(Format('Route: %.1f km, %.0f min',
    [aRoute.Distance / 1000, aRoute.Duration / 60]));
end;
```

To calculate the route with no network connection, handle OnCalculateRoute with the offline router, as shown in TsgcMapOfflineRouter.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Waypoints[Index: Integer]: TsgcMapCoord (read-only)` | [TsgcMapCoord](../types/TsgcMapCoord.md) | `__property TsgcMapCoord Waypoints[Index: Integer] /* read-only */;` | The waypoints and their markers. Read only. |
| `WaypointMarkers[Index: Integer]: TsgcMapMarker (read-only)` | [TsgcMapMarker](../types/TsgcMapMarker.md) | `__property TsgcMapMarker * WaypointMarkers[Index: Integer] /* read-only */;` | The waypoints and their markers. Read only. |
| `Route: TsgcMapRoute (read-only)` | [TsgcMapRoute](../types/TsgcMapRoute.md) | `__property TsgcMapRoute * Route /* read-only */;` | The main route, its polyline and every route of the last calculation (index 0 is the main route). Read only. |
| `RoutePolyline: TsgcMapPolyline (read-only)` | [TsgcMapPolyline](../types/TsgcMapPolyline.md) | `__property TsgcMapPolyline * RoutePolyline /* read-only */;` | The main route, its polyline and every route of the last calculation (index 0 is the main route). Read only. |
| `Routes: TsgcMapRoutes (read-only)` | [TsgcMapRoutes](../types/TsgcMapRoutes.md) | `__property TsgcMapRoutes * Routes /* read-only */;` | The main route, its polyline and every route of the last calculation (index 0 is the main route). Read only. |
| `Markers: TsgcMapMarkers` | [TsgcMapMarkers](../types/TsgcMapMarkers.md) | `__property TsgcMapMarkers * Markers;` | Collection of the waypoint markers, for example Map.Markers. |
| `Polylines: TsgcMapPolylines` | [TsgcMapPolylines](../types/TsgcMapPolylines.md) | `__property TsgcMapPolylines * Polylines;` | Collection of the route polylines, for example Map.Polylines. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | False detaches the calculator from Markers and Polylines: no tracking of marker drags and no automatic calculation. |
| `AutoCalculate: Boolean` | `Boolean` | `__property bool AutoCalculate;` | Recalculates after every change of the waypoints. |
| `MarkerTagBase: Integer` | `Integer` | `__property int MarkerTagBase;` | First Tag used for the markers and polylines of the calculator. |
| `RouteColor: TColor` | `TColor` | `__property TColor RouteColor;` | Color and width of the route polyline. |
| `RouteWidth: Integer` | `Integer` | `__property int RouteWidth;` | Color and width of the route polyline. |
| `WaypointColor: TColor` | `TColor` | `__property TColor WaypointColor;` | Color of the waypoint markers. |
| `ShowAlternatives: Boolean` | `Boolean` | `__property bool ShowAlternatives;` | Draws the alternative routes too. |
| `Directions: TsgcMapDirections` | [TsgcMapDirections](../types/TsgcMapDirections.md) | `__property TsgcMapDirections * Directions;` | Online route engine, used when OnCalculateRoute does not handle the request. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnCalculateRoute: TsgcMapCalculateRouteEvent` | [TsgcMapCalculateRouteEvent](../types/TsgcMapCalculateRouteEvent.md) | `__property TsgcMapCalculateRouteEvent OnCalculateRoute;` | Fired first on every calculation. Fill aRoute and set aHandled to True to use your own engine. |
| `OnRouteCalculated: TsgcMapRouteCalculatedEvent` | [TsgcMapRouteCalculatedEvent](../types/TsgcMapRouteCalculatedEvent.md) | `__property TsgcMapRouteCalculatedEvent OnRouteCalculated;` | A new route was calculated and drawn. |
| `OnWaypointsChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnWaypointsChanged;` | The waypoints changed. |
| `OnError: TsgcMapRouteCalculatorErrorEvent` | [TsgcMapRouteCalculatorErrorEvent](../types/TsgcMapRouteCalculatorErrorEvent.md) | `__property TsgcMapRouteCalculatorErrorEvent OnError;` | The calculation failed. |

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

| Methods | Description |
| --- | --- |
| `AddWaypoint` | Appends a waypoint and returns its index. |
| `InsertWaypoint` | Inserts a waypoint. |
| `MoveWaypoint` | Moves a waypoint. |
| `RemoveWaypoint` | Removes one or every waypoint. |
| `ClearWaypoints` | Removes one or every waypoint. |
| `WaypointCount` | Number of waypoints. |
| `AddWaypointNearestSegment` | Inserts a waypoint between the two waypoints whose leg is nearest to the point, as dragging the route line does. |
| `Calculate` | Synchronous calculation: OnCalculateRoute, then Directions.GetRoute. |
| `CalculateAsync` | OnCalculateRoute, applied at once when handled, otherwise Directions.GetRouteAsync. The events fire in the main thread. |
| `SelectRoute` | Makes an alternative route the main route, redraws and fires OnRouteCalculated. |

## Method details

### AddWaypoint

Appends a waypoint and returns its index.

```pascal
function AddWaypoint(aLat, aLon: Double): Integer;
```

```cpp
int __fastcall AddWaypoint(double aLat, double aLon);
```

### InsertWaypoint

Inserts a waypoint.

```pascal
procedure InsertWaypoint(aIndex: Integer; aLat, aLon: Double);
```

```cpp
void __fastcall InsertWaypoint(int aIndex, double aLat, double aLon);
```

### MoveWaypoint

Moves a waypoint.

```pascal
procedure MoveWaypoint(aIndex: Integer; aLat, aLon: Double);
```

```cpp
void __fastcall MoveWaypoint(int aIndex, double aLat, double aLon);
```

### RemoveWaypoint

Removes one or every waypoint.

```pascal
procedure RemoveWaypoint(aIndex: Integer);
```

```cpp
void __fastcall RemoveWaypoint(int aIndex);
```

### ClearWaypoints

Removes one or every waypoint.

```pascal
procedure ClearWaypoints;
```

```cpp
void __fastcall ClearWaypoints();
```

### WaypointCount

Number of waypoints.

```pascal
function WaypointCount: Integer;
```

```cpp
int __fastcall WaypointCount();
```

### AddWaypointNearestSegment

Inserts a waypoint between the two waypoints whose leg is nearest to the point, as dragging the route line does.

```pascal
function AddWaypointNearestSegment(aLat, aLon: Double): Integer;
```

```cpp
int __fastcall AddWaypointNearestSegment(double aLat, double aLon);
```

### Calculate

Synchronous calculation: OnCalculateRoute, then Directions.GetRoute.

```pascal
function Calculate: Boolean;
```

```cpp
bool __fastcall Calculate();
```

### CalculateAsync

OnCalculateRoute, applied at once when handled, otherwise Directions.GetRouteAsync. The events fire in the main thread.

```pascal
procedure CalculateAsync;
```

```cpp
void __fastcall CalculateAsync();
```

### SelectRoute

Makes an alternative route the main route, redraws and fires OnRouteCalculated.

```pascal
procedure SelectRoute(aIndex: Integer);
```

```cpp
void __fastcall SelectRoute(int aIndex);
```

