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
| `BarMinType: TsgcPivotBarValueType` | [TsgcPivotBarValueType](./TsgcPivotBarValueType.md) |
| `BarMinValue: Double` | `Double` |
| `BarMaxType: TsgcPivotBarValueType` | [TsgcPivotBarValueType](./TsgcPivotBarValueType.md) |
| `BarMaxValue: Double` | `Double` |
| `BarColor: TsgcUIColor` | `TsgcUIColor` |
| `BarNegativeColor: TsgcUIColor` | `TsgcUIColor` |
| `BarBorderColor: TsgcUIColor` | `TsgcUIColor` |
| `BarGradient: Boolean` | `Boolean` |
| `BarAxis: TsgcPivotBarAxis` | [TsgcPivotBarAxis](./TsgcPivotBarAxis.md) |
| `IconSet: TsgcPivotIconSet` | [TsgcPivotIconSet](./TsgcPivotIconSet.md) |
| `IconValueType: TsgcPivotIconValueType` | [TsgcPivotIconValueType](./TsgcPivotIconValueType.md) |
| `IconThresholds: string` | `string` |
| `IconReverse: Boolean` | `Boolean` |
| `ShowValue: Boolean` | `Boolean` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Matches(aValue: Double): Boolean;
function InScope(aKind: TsgcPivotItemKind): Boolean;
function ScaleColor(aValue, aMin, aMax: Double): TsgcUIColor;
function BarRange(const aSorted: array of Double; out aMin, aMax: Double): Boolean;
function BarSpan(aValue, aMin, aMax: Double; out aFrom, aTo, aAxis: Double): Boolean;
function IconCount: Integer;
function IconThreshold(aIndex: Integer; const aSorted: array of Double): Double;
function IconIndex(aValue: Double; const aSorted: array of Double): Integer;
```

