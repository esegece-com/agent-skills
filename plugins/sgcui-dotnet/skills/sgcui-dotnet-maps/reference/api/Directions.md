# Directions

namespace: esegece.sgcMaps.Services
assembly: esegece.sgcMaps
host: none (model, shared by every host)
delphi: TsgcMapDirections (unit sgcMaps_Directions)

Add `using esegece.sgcMaps.Services;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Alternatives { get; set; }` | `bool` |
| `string ApiKey { get; set; }` | `string` |
| `bool AvoidFerries { get; set; }` | `bool` |
| `bool AvoidHighways { get; set; }` | `bool` |
| `bool AvoidTolls { get; set; }` | `bool` |
| `string Language { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `bool OptimizeWaypoints { get; set; }` | `bool` |
| `string OsrmUrl { get; set; }` | `string` |
| `DirectionsProvider Provider { get; set; }` | [DirectionsProvider](../types/DirectionsProvider.md) |
| `string Referer { get; set; }` | `string` |
| `int Timeout { get; set; }` | `int` |
| `TravelMode TravelMode { get; set; }` | [TravelMode](../types/TravelMode.md) |
| `string UserAgent { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `Error` | `EventHandler<MapServiceErrorEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `string BuildBody(IReadOnlyList<MapCoord> waypoints)` | `string` |
| `string[] BuildHeaders()` | `string[]` |
| `string BuildUrl(IReadOnlyList<MapCoord> waypoints)` | `string` |
| `void Dispose()` | `void` |
| `Task<IReadOnlyList<Route>> GetRouteAsync(IReadOnlyList<MapCoord> waypoints, CancellationToken cancellationToken)` | `Task<IReadOnlyList<Route>>` |
| `string ValidateRequest(IReadOnlyList<MapCoord> waypoints)` | `string` |

