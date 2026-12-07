# TsgcGridFormatRule

kind: class
unit: sgcGrid_Format

## Properties

| Delphi | Type |
| --- | --- |
| `RangeMin: Double (read-only)` | `Double` |
| `RangeMid: Double (read-only)` | `Double` |
| `RangeMax: Double (read-only)` | `Double` |
| `RangeValid: Boolean (read-only)` | `Boolean` |
| `Kind: TsgcGridFormatRuleKind` | [TsgcGridFormatRuleKind](./TsgcGridFormatRuleKind.md) |
| `FieldName: string` | `string` |
| `Value: string` | `string` |
| `Value2: string` | `string` |
| `BackColor: TsgcUIColor` | `TsgcUIColor` |
| `ForeColor: TsgcUIColor` | `TsgcUIColor` |
| `Bold: Boolean` | `Boolean` |
| `Italic: Boolean` | `Boolean` |
| `Underline: Boolean` | `Boolean` |
| `StrikeOut: Boolean` | `Boolean` |
| `ApplyToRow: Boolean` | `Boolean` |
| `Enabled: Boolean` | `Boolean` |
| `StopOnMatch: Boolean` | `Boolean` |
| `Icon: TsgcGridFormatIcon` | [TsgcGridFormatIcon](./TsgcGridFormatIcon.md) |
| `IconColor: TsgcUIColor` | `TsgcUIColor` |
| `ImageIndex: Integer` | `Integer` |
| `IconOnly: Boolean` | `Boolean` |
| `MinType: TsgcGridScaleValueType` | [TsgcGridScaleValueType](./TsgcGridScaleValueType.md) |
| `MinValue: Double` | `Double` |
| `MidType: TsgcGridScaleValueType` | [TsgcGridScaleValueType](./TsgcGridScaleValueType.md) |
| `MidValue: Double` | `Double` |
| `MaxType: TsgcGridScaleValueType` | [TsgcGridScaleValueType](./TsgcGridScaleValueType.md) |
| `MaxValue: Double` | `Double` |
| `MinColor: TsgcUIColor` | `TsgcUIColor` |
| `MidColor: TsgcUIColor` | `TsgcUIColor` |
| `MaxColor: TsgcUIColor` | `TsgcUIColor` |
| `BarColor: TsgcUIColor` | `TsgcUIColor` |
| `BarNegativeColor: TsgcUIColor` | `TsgcUIColor` |
| `BarGradient: Boolean` | `Boolean` |
| `BarAxis: TsgcGridBarAxis` | [TsgcGridBarAxis](./TsgcGridBarAxis.md) |
| `ShowValue: Boolean` | `Boolean` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Matches(const aValue: Variant; aDataType: TsgcGridDataType): Boolean;
function ScaleColor(aValue: Double): TsgcUIColor;
function BarSpan(aValue: Double; out aFrom, aTo, aAxis: Double): Boolean;
```

