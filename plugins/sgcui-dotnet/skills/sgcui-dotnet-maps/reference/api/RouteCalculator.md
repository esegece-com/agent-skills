# RouteCalculator

namespace: esegece.sgcMaps.Services
assembly: esegece.sgcMaps
host: none (model, shared by every host)
delphi: TsgcMapRouteCalculator (unit sgcMaps_RouteCalculator)

Add `using esegece.sgcMaps.Services;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_RouteCalculator

Interactive route editing on a map. The waypoints are draggable markers in **Markers** and the route is a polyline in **Polylines**; point both at the collections of a map control. Dragging a waypoint, adding one or removing one recalculates the route when **AutoCalculate** is True. Needs Delphi XE2 or later; the Directions property needs Delphi XE8.

The route engine is the **OnCalculateRoute** event, where any engine can fill the route (for example TsgcMapOfflineRouter), or, when the event does not handle it, the online TsgcMapDirections assigned to **Directions**.

Waypoint markers get Tag = MarkerTagBase + index and the route polyline Tag = MarkerTagBase. With ShowAlternatives the alternative routes are drawn as thinner grey polylines with Tag = MarkerTagBase + 1.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | False detaches the calculator from Markers and Polylines: no tracking of marker drags and no automatic calculation. |
| `bool AutoCalculate { get; set; }` | `bool` | Recalculates after every change of the waypoints. |
| `Directions Directions { get; set; }` | `Directions` | Online route engine, used when OnCalculateRoute does not handle the request. |
| `int MarkerTagBase { get; set; }` | `int` | First Tag used for the markers and polylines of the calculator. |
| `MapItemCollection<Marker> Markers { get; set; }` | [MapItemCollection<Marker>](../types/MapItemCollection`1.md) | Collection of the waypoint markers, for example Map.Markers. |
| `MapItemCollection<Polyline> Polylines { get; set; }` | [MapItemCollection<Polyline>](../types/MapItemCollection`1.md) | Collection of the route polylines, for example Map.Polylines. |
| `Route Route { get; }` | [Route](../types/Route.md) | The main route, its polyline and every route of the last calculation (index 0 is the main route). Read only. |
| `uint RouteColor { get; set; }` | `uint` | Color and width of the route polyline. |
| `Polyline RoutePolyline { get; }` | [Polyline](../types/Polyline.md) | The main route, its polyline and every route of the last calculation (index 0 is the main route). Read only. |
| `int RouteWidth { get; set; }` | `int` | Color and width of the route polyline. |
| `IReadOnlyList<Route> Routes { get; }` | `IReadOnlyList<Route>` | The main route, its polyline and every route of the last calculation (index 0 is the main route). Read only. |
| `bool ShowAlternatives { get; set; }` | `bool` | Draws the alternative routes too. |
| `uint WaypointColor { get; set; }` | `uint` | Color of the waypoint markers. |
| `int WaypointCount { get; }` | `int` | Number of waypoints. |
| `IReadOnlyList<MapCoord> Waypoints { get; }` | `IReadOnlyList<MapCoord>` | The waypoints and their markers. Read only. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `CalculateRoute` | `EventHandler<CalculateRouteEventArgs>` | |
| `Error` | `EventHandler<MapServiceErrorEventArgs>` | |
| `RouteCalculated` | `EventHandler` | |
| `WaypointsChanged` | `EventHandler` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int AddWaypoint(double latitude, double longitude)` | `int` | Appends a waypoint and returns its index. |
| `int AddWaypointNearestSegment(double latitude, double longitude)` | `int` | Inserts a waypoint between the two waypoints whose leg is nearest to the point, as dragging the route line does. |
| `Task<bool> CalculateAsync(CancellationToken cancellationToken)` | `Task<bool>` | OnCalculateRoute, applied at once when handled, otherwise Directions.GetRouteAsync. The events fire in the main thread. |
| `void ClearWaypoints()` | `void` | Removes one or every waypoint. |
| `Marker GetWaypointMarker(int index)` | [Marker](../types/Marker.md) | |
| `void InsertWaypoint(int index, double latitude, double longitude)` | `void` | Inserts a waypoint. |
| `void MoveWaypoint(int index, double latitude, double longitude)` | `void` | Moves a waypoint. |
| `void RemoveWaypoint(int index)` | `void` | Removes one or every waypoint. |
| `void SelectRoute(int index)` | `void` | Makes an alternative route the main route, redraws and fires OnRouteCalculated. |

