# RouteLeg

namespace: esegece.sgcMaps.Services
assembly: esegece.sgcMaps

## Properties

| Property | Type |
| --- | --- |
| `double Distance { get; set; }` | `double` |
| `double Duration { get; set; }` | `double` |
| `IReadOnlyList<RouteStep> Steps { get; }` | `IReadOnlyList<RouteStep>` |
| `string Summary { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `RouteStep AddStep()` | `RouteStep` |
| `void ClearSteps()` | `void` |

