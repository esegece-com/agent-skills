# TsgcMapRouteLeg

kind: class
unit: sgcMaps_Directions

## Properties

| Delphi | Type |
| --- | --- |
| `Steps[Index: Integer]: TsgcMapRouteStep (read-only)` | [TsgcMapRouteStep](./TsgcMapRouteStep.md) |
| `Distance: Double` | `Double` |
| `Duration: Double` | `Double` |
| `Summary: string` | `string` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function AddStep: TsgcMapRouteStep;
procedure ClearSteps;
function StepCount: Integer;
```

