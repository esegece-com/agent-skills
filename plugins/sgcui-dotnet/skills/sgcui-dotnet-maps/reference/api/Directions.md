# Directions

namespace: esegece.sgcMaps.Services
assembly: esegece.sgcMaps
host: none (model, shared by every host)
delphi: TsgcMapDirections (unit sgcMaps_Directions)

Add `using esegece.sgcMaps.Services;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_Directions

Calculates a route through two or more waypoints with an online routing service. Distances are in meters and durations in seconds.

The component descends from TsgcMapService and inherits **ApiKey**, **Language**, **Timeout**, **UserAgent**, **Referer**, **LastError** and **OnError**. It needs Delphi XE8 or later. The synchronous methods never raise: they return False and set LastError. The asynchronous methods raise their events in the main thread.

### Providers

| Provider | Service | Key |
| --- | --- | --- |
| mdpOSRM | OSRM. The default OSRMURL is the public demo server of the OSRM project, which allows light use only and serves the car profile only. Use your own osrm-routed for production and for walking and cycling. | No |
| mdpOpenRouteService | OpenRouteService Directions | Yes |
| mdpGoogleRoutes | Google Routes API | Yes |
| mdpHere | HERE Routing | Yes |
| mdpAzure | Azure Maps Route | Yes |
| mdpMapBox | Mapbox Directions | Yes |
| mdpGeoApify | Geoapify Routing | Yes |

Every provider returns the turn by turn instructions in **Language**, except OSRM, which returns none: for OSRM the component builds short English instructions.

### Route results

| Class | Members |
| --- | --- |
| TsgcMapRoutes | Count and Items[Index] (default property) of TsgcMapRoute. |
| TsgcMapRoute | Distance, Duration, Summary, the geometry (Points, PointCount, GetPoints), the legs (Legs, LegCount) and the bounding box (BoundsNorth, BoundsSouth, BoundsEast, BoundsWest, CalcBounds). |
| TsgcMapRouteLeg | The part of the route between two consecutive waypoints: Distance, Duration, Summary, Steps and StepCount. |
| TsgcMapRouteStep | One maneuver: Instruction, Maneuver, StreetName, Distance, Duration, Latitude, Longitude and PointIndex (its position in the route geometry). |

**sgcMapAddRouteToPolylines**(aRoute, aPolylines, aColor, aWidth) adds a polyline with the geometry of a route to a map and returns it.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Alternatives { get; set; }` | `bool` | Requests alternative routes. |
| `string ApiKey { get; set; }` | `string` | |
| `bool AvoidFerries { get; set; }` | `bool` | Route restrictions, for the providers that support them. |
| `bool AvoidHighways { get; set; }` | `bool` | Route restrictions, for the providers that support them. |
| `bool AvoidTolls { get; set; }` | `bool` | Route restrictions, for the providers that support them. |
| `string Language { get; set; }` | `string` | |
| `string LastError { get; }` | `string` | |
| `bool OptimizeWaypoints { get; set; }` | `bool` | Lets the provider reorder the intermediate waypoints. |
| `string OsrmUrl { get; set; }` | `string` | Base URL of the OSRM server. |
| `DirectionsProvider Provider { get; set; }` | [DirectionsProvider](../types/DirectionsProvider.md) | The routing service. |
| `string Referer { get; set; }` | `string` | |
| `int Timeout { get; set; }` | `int` | |
| `TravelMode TravelMode { get; set; }` | [TravelMode](../types/TravelMode.md) | mtmDriving, mtmWalking, mtmCycling or mtmTruck. IsTravelModeSupported tells which modes a provider accepts. |
| `string UserAgent { get; set; }` | `string` | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `Error` | `EventHandler<MapServiceErrorEventArgs>` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `string BuildBody(IReadOnlyList<MapCoord> waypoints)` | `string` | |
| `string[] BuildHeaders()` | `string[]` | |
| `string BuildUrl(IReadOnlyList<MapCoord> waypoints)` | `string` | |
| `void Dispose()` | `void` | |
| `Task<IReadOnlyList<Route>> GetRouteAsync(IReadOnlyList<MapCoord> waypoints, CancellationToken cancellationToken)` | `Task<IReadOnlyList<Route>>` | Asynchronous GetRoute. The routes arrive in OnRouteResult. |
| `string ValidateRequest(IReadOnlyList<MapCoord> waypoints)` | `string` | An empty string when the request can be sent, otherwise the reason it cannot. |

