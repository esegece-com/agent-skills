# OfflineRouter

namespace: esegece.sgcMaps.Offline
assembly: esegece.sgcMaps.Offline
host: none (model, shared by every host)
delphi: TsgcMapOfflineRouter (unit sgcMaps_OfflineRouter)

Add `using esegece.sgcMaps.Offline;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_OfflineRouter

**Registered and Trial editions only** (excluded from the Community edition; see Editions).

Calculates routes with no network connection, on a route graph file (**.sgcgraph**) built from OpenStreetMap data. Needs Delphi XE2 or later.

Build the graph once from an OpenStreetMap extract (.osm.pbf, or .osm XML) with **TsgcMapRouteGraphBuilder**, declared in the same unit, or with the RouteGraphBuilder tool in Tools\Maps. The router fills the same TsgcMapRoute class as TsgcMapDirections, so a route from either engine is drawn and inspected the same way. A route through several waypoints has one leg per pair of consecutive waypoints.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; }` | `bool` | Opens or closes the graph. |
| `int EdgeCount { get; }` | `int` | Size of the loaded graph. Read only. |
| `string GraphFile { get; set; }` | `string` | The .sgcgraph file. |
| `string LastError { get; }` | `string` | Error of the last failed call. Read only. |
| `OfflineRouterProfile Profile { get; set; }` | [OfflineRouterProfile](../types/OfflineRouterProfile.md) | morCar, morBike or morFoot. |
| `int VertexCount { get; }` | `int` | Size of the loaded graph. Read only. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Close()` | `void` | Loads or releases the graph. |
| `void Dispose()` | `void` | |
| `bool GetRoute(IReadOnlyList<MapCoord> waypoints, Route route)` | `bool` | Calculates the route. False when no route was found, with the reason in LastError. |
| `bool GetRoute(Route route, MapCoord[] waypoints)` | `bool` | Calculates the route. False when no route was found, with the reason in LastError. |
| `void Open()` | `void` | Loads or releases the graph. |

