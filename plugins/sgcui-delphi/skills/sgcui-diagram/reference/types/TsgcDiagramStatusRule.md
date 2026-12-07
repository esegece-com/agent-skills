# TsgcDiagramStatusRule

kind: class
unit: sgcDiagram_Status

## Properties

| Delphi | Type |
| --- | --- |
| `Field: string` | `string` |
| `Value: string` | `string` |
| `Value2: string` | `string` |
| `Priority: Integer` | `Integer` |
| `Fill: TsgcUIColor` | `TsgcUIColor` |
| `Stroke: TsgcUIColor` | `TsgcUIColor` |
| `StrokeWidth: Double` | `Double` |
| `TextColor: TsgcUIColor` | `TsgcUIColor` |
| `BadgeText: string` | `string` |
| `BadgeColor: TsgcUIColor` | `TsgcUIColor` |
| `Blink: Boolean` | `Boolean` |
| `Opacity: Integer` | `Integer` |
| `Hide: Boolean` | `Boolean` |
| `Dash: TsgcDiagramStatusDash` | [TsgcDiagramStatusDash](./TsgcDiagramStatusDash.md) |
| `Animate: Boolean` | `Boolean` |
| `State: TsgcDiagramProcessState` | [TsgcDiagramProcessState](./TsgcDiagramProcessState.md) |
| `Flow: TsgcDiagramProcessFlow` | [TsgcDiagramProcessFlow](./TsgcDiagramProcessFlow.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Matches(const aValue: Variant): Boolean;
```

