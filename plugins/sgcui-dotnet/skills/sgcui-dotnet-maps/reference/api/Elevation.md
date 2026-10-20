# Elevation

namespace: esegece.sgcMaps.Services
assembly: esegece.sgcMaps
host: none (model, shared by every host)
delphi: TsgcMapElevation (unit sgcMaps_Elevation)

Add `using esegece.sgcMaps.Services;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string ApiKey { get; set; }` | `string` |
| `int BatchSize { get; }` | `int` |
| `string Dataset { get; set; }` | `string` |
| `string Language { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `ElevationProvider Provider { get; set; }` | [ElevationProvider](../types/ElevationProvider.md) |
| `string Referer { get; set; }` | `string` |
| `int Timeout { get; set; }` | `int` |
| `string UserAgent { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `Error` | `EventHandler<MapServiceErrorEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `string BuildBody(IReadOnlyList<MapCoord> points, int start, int count)` | `string` |
| `string[] BuildRequests(IReadOnlyList<MapCoord> points)` | `string[]` |
| `string BuildUrl(IReadOnlyList<MapCoord> points, int start, int count)` | `string` |
| `void Dispose()` | `void` |
| `Task<IReadOnlyList<ElevationResult>> GetElevationAlongPathAsync(IReadOnlyList<MapCoord> points, int samples, CancellationToken cancellationToken)` | `Task<IReadOnlyList<ElevationResult>>` |
| `Task<IReadOnlyList<ElevationResult>> GetElevationsAsync(IReadOnlyList<MapCoord> points, CancellationToken cancellationToken)` | `Task<IReadOnlyList<ElevationResult>>` |

