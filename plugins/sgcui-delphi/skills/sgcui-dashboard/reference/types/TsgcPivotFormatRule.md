# TsgcPivotFormatRule

kind: class
unit: sgcPivotGrid_Format

## Properties

| Delphi | Type |
| --- | --- |
| `Kind: TsgcPivotFormatRuleKind` | [TsgcPivotFormatRuleKind](./TsgcPivotFormatRuleKind.md) |
| `Measure: Integer` | `Integer` |
| `Value: Double` | `Double` |
| `Value2: Double` | `Double` |
| `BackColor: TsgcUIColor` | `TsgcUIColor` |
| `ForeColor: TsgcUIColor` | `TsgcUIColor` |
| `Bold: Boolean` | `Boolean` |
| `MinColor: TsgcUIColor` | `TsgcUIColor` |
| `MaxColor: TsgcUIColor` | `TsgcUIColor` |
| `Scope: TsgcPivotFormatScopes` | `TsgcPivotFormatScopes` |
| `Enabled: Boolean` | `Boolean` |
| `StopOnMatch: Boolean` | `Boolean` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Matches(aValue: Double): Boolean;
function InScope(aKind: TsgcPivotItemKind): Boolean;
function ScaleColor(aValue, aMin, aMax: Double): TsgcUIColor;
```

