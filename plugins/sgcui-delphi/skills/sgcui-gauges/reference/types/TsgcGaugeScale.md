# TsgcGaugeScale

kind: class
unit: sgcGauges_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Minimum: Double` | `Double` |
| `Maximum: Double` | `Double` |
| `Mapping: TsgcGaugeScaleMapping` | [TsgcGaugeScaleMapping](./TsgcGaugeScaleMapping.md) |
| `Reversed: Boolean` | `Boolean` |
| `Radius: Double` | `Double` |
| `Offset: Double` | `Double` |
| `Thickness: Double` | `Double` |
| `MajorInterval: Double` | `Double` |
| `MinorCount: Integer` | `Integer` |
| `TickPlacement: TsgcGaugeTickPlacement` | [TsgcGaugeTickPlacement](./TsgcGaugeTickPlacement.md) |
| `TickColor: TsgcUIColor` | `TsgcUIColor` |
| `ShowLabels: Boolean` | `Boolean` |
| `LabelFormat: string` | `string` |
| `LabelFont: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |
| `Ranges: TsgcGaugeRanges` | [TsgcGaugeRanges](./TsgcGaugeRanges.md) |
| `Visible: Boolean` | `Boolean` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Gauge: TsgcCustomGauge;
function MajorStep: Double;
function ValueToRatio(const aValue: Double): Double;
```

