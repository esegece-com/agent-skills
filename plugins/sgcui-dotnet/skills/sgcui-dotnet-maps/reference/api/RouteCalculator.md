# RouteCalculator

namespace: esegece.sgcMaps.Services
assembly: esegece.sgcMaps
host: none (model, shared by every host)
delphi: TsgcMapRouteCalculator (unit sgcMaps_RouteCalculator)

Add `using esegece.sgcMaps.Services;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `bool AutoCalculate { get; set; }` | `bool` |
| `Directions Directions { get; set; }` | `Directions` |
| `int MarkerTagBase { get; set; }` | `int` |
| `MapItemCollection<Marker> Markers { get; set; }` | [MapItemCollection<Marker>](../types/MapItemCollection`1.md) |
| `MapItemCollection<Polyline> Polylines { get; set; }` | [MapItemCollection<Polyline>](../types/MapItemCollection`1.md) |
| `Route Route { get; }` | [Route](../types/Route.md) |
| `uint RouteColor { get; set; }` | `uint` |
| `Polyline RoutePolyline { get; }` | [Polyline](../types/Polyline.md) |
| `int RouteWidth { get; set; }` | `int` |
| `IReadOnlyList<Route> Routes { get; }` | `IReadOnlyList<Route>` |
| `bool ShowAlternatives { get; set; }` | `bool` |
| `uint WaypointColor { get; set; }` | `uint` |
| `int WaypointCount { get; }` | `int` |
| `IReadOnlyList<MapCoord> Waypoints { get; }` | `IReadOnlyList<MapCoord>` |

## Events

| Event | Handler |
| --- | --- |
| `CalculateRoute` | `EventHandler<CalculateRouteEventArgs>` |
| `Error` | `EventHandler<MapServiceErrorEventArgs>` |
| `RouteCalculated` | `EventHandler` |
| `WaypointsChanged` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `int AddWaypoint(double latitude, double longitude)` | `int` |
| `int AddWaypointNearestSegment(double latitude, double longitude)` | `int` |
| `Task<bool> CalculateAsync(CancellationToken cancellationToken)` | `Task<bool>` |
| `void ClearWaypoints()` | `void` |
| `Marker GetWaypointMarker(int index)` | [Marker](../types/Marker.md) |
| `void InsertWaypoint(int index, double latitude, double longitude)` | `void` |
| `void MoveWaypoint(int index, double latitude, double longitude)` | `void` |
| `void RemoveWaypoint(int index)` | `void` |
| `void SelectRoute(int index)` | `void` |

