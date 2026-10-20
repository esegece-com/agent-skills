# OfflineRouter

namespace: esegece.sgcMaps.Offline
assembly: esegece.sgcMaps.Offline
host: none (model, shared by every host)
delphi: TsgcMapOfflineRouter (unit sgcMaps_OfflineRouter)

Add `using esegece.sgcMaps.Offline;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; }` | `bool` |
| `int EdgeCount { get; }` | `int` |
| `string GraphFile { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `OfflineRouterProfile Profile { get; set; }` | [OfflineRouterProfile](../types/OfflineRouterProfile.md) |
| `int VertexCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Close()` | `void` |
| `void Dispose()` | `void` |
| `bool GetRoute(IReadOnlyList<MapCoord> waypoints, Route route)` | `bool` |
| `bool GetRoute(Route route, MapCoord[] waypoints)` | `bool` |
| `void Open()` | `void` |

