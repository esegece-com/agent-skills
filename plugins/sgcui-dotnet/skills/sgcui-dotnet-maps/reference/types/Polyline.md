# Polyline

namespace: esegece.sgcMaps
assembly: esegece.sgcMaps

## Properties

| Property | Type |
| --- | --- |
| `uint Color { get; set; }` | `uint` |
| `bool Dashed { get; set; }` | `bool` |
| `bool Editable { get; set; }` | `bool` |
| `bool Geodesic { get; set; }` | `bool` |
| `double Opacity { get; set; }` | `double` |
| `int PointCount { get; }` | `int` |
| `IReadOnlyList<MapCoord> Points { get; }` | `IReadOnlyList<MapCoord>` |
| `int Tag { get; set; }` | `int` |
| `bool Visible { get; set; }` | `bool` |
| `int Width { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `Changed` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddPoint(double latitude, double longitude)` | `void` |
| `void Assign(MapItem source)` | `void` |
| `void ClearPoints()` | `void` |
| `MapCoord GetPoint(int index)` | [MapCoord](MapCoord.md) |

