# Polygon

namespace: esegece.sgcMaps
assembly: esegece.sgcMaps

## Properties

| Property | Type |
| --- | --- |
| `bool Editable { get; set; }` | `bool` |
| `uint FillColor { get; set; }` | `uint` |
| `double FillOpacity { get; set; }` | `double` |
| `PolygonHoles Holes { get; }` | `PolygonHoles` |
| `int PointCount { get; }` | `int` |
| `IReadOnlyList<MapCoord> Points { get; }` | `IReadOnlyList<MapCoord>` |
| `uint StrokeColor { get; set; }` | `uint` |
| `int StrokeWidth { get; set; }` | `int` |
| `int Tag { get; set; }` | `int` |
| `bool Visible { get; set; }` | `bool` |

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

