# Route

namespace: esegece.sgcMaps.Services
assembly: esegece.sgcMaps

## Properties

| Property | Type |
| --- | --- |
| `double BoundsEast { get; set; }` | `double` |
| `double BoundsNorth { get; set; }` | `double` |
| `double BoundsSouth { get; set; }` | `double` |
| `double BoundsWest { get; set; }` | `double` |
| `double Distance { get; set; }` | `double` |
| `double Duration { get; set; }` | `double` |
| `IReadOnlyList<RouteLeg> Legs { get; }` | `IReadOnlyList<RouteLeg>` |
| `IReadOnlyList<MapCoord> Points { get; }` | `IReadOnlyList<MapCoord>` |
| `string Summary { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `RouteLeg AddLeg()` | [RouteLeg](RouteLeg.md) |
| `void AddPoint(double latitude, double longitude)` | `void` |
| `Polyline AddToPolylines(MapItemCollection<Polyline> polylines, uint color, int width)` | [Polyline](Polyline.md) |
| `void CalcBounds()` | `void` |
| `void Clear()` | `void` |
| `void ClearPoints()` | `void` |

