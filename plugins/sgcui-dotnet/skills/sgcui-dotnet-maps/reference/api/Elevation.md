# Elevation

namespace: esegece.sgcMaps.Services
assembly: esegece.sgcMaps
host: none (model, shared by every host)
delphi: TsgcMapElevation (unit sgcMaps_Elevation)

Add `using esegece.sgcMaps.Services;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcMaps_Elevation

Returns the terrain elevation of a list of points, or of evenly spaced samples along a path, for example an elevation profile of a route. Long lists are split into batches automatically.

The component descends from TsgcMapService and inherits **ApiKey**, **Language**, **Timeout**, **UserAgent**, **Referer**, **LastError** and **OnError**. It needs Delphi XE8 or later. The synchronous methods never raise: they return False and set LastError. The asynchronous methods raise their events in the main thread.

### Providers

| Provider | Service | Points per request | Key |
| --- | --- | --- | --- |
| meOpenElevation | Open-Elevation | 200 | No |
| meOpenTopoData | OpenTopoData. The default. The public API is throttled to one request per second. | 100 | No |
| meGoogle | Google Elevation API | 256 | Yes |

### Results

Each result is a TsgcMapElevationResult with **Latitude**, **Longitude**, **Elevation** (meters above sea level), **HasElevation** (False when the provider has no data for the point) and **Distance** (meters from the first point, filled by GetElevationAlongPath).

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string ApiKey { get; set; }` | `string` | |
| `int BatchSize { get; }` | `int` | Maximum points per request of the current provider. |
| `string Dataset { get; set; }` | `string` | OpenTopoData dataset: srtm90m, srtm30m, aster30m, eudem25m and others. |
| `string Language { get; set; }` | `string` | |
| `string LastError { get; }` | `string` | |
| `ElevationProvider Provider { get; set; }` | [ElevationProvider](../types/ElevationProvider.md) | The elevation service. |
| `string Referer { get; set; }` | `string` | |
| `int Timeout { get; set; }` | `int` | |
| `string UserAgent { get; set; }` | `string` | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `Error` | `EventHandler<MapServiceErrorEventArgs>` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `string BuildBody(IReadOnlyList<MapCoord> points, int start, int count)` | `string` | |
| `string[] BuildRequests(IReadOnlyList<MapCoord> points)` | `string[]` | |
| `string BuildUrl(IReadOnlyList<MapCoord> points, int start, int count)` | `string` | |
| `void Dispose()` | `void` | |
| `Task<IReadOnlyList<ElevationResult>> GetElevationAlongPathAsync(IReadOnlyList<MapCoord> points, int samples, CancellationToken cancellationToken)` | `Task<IReadOnlyList<ElevationResult>>` | Asynchronous versions. The results arrive in OnElevationResult. |
| `Task<IReadOnlyList<ElevationResult>> GetElevationsAsync(IReadOnlyList<MapCoord> points, CancellationToken cancellationToken)` | `Task<IReadOnlyList<ElevationResult>>` | Asynchronous versions. The results arrive in OnElevationResult. |

