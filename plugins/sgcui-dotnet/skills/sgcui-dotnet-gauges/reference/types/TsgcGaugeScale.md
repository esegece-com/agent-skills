# TsgcGaugeScale

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges

## Properties

| Property | Type |
| --- | --- |
| `TsgcGaugeCollection Collection { get; }` | `TsgcGaugeCollection` |
| `int Index { get; }` | `int` |
| `TsgcUITextStyle LabelFont { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `string LabelFormat { get; set; }` | `string` |
| `double MajorInterval { get; set; }` | `double` |
| `TsgcGaugeScaleMapping Mapping { get; set; }` | `TsgcGaugeScaleMapping` |
| `double Maximum { get; set; }` | `double` |
| `double Minimum { get; set; }` | `double` |
| `int MinorCount { get; set; }` | `int` |
| `double Offset { get; set; }` | `double` |
| `double Radius { get; set; }` | `double` |
| `TsgcGaugeRanges Ranges { get; set; }` | `TsgcGaugeRanges` |
| `bool Reversed { get; set; }` | `bool` |
| `bool ShowLabels { get; set; }` | `bool` |
| `double Thickness { get; set; }` | `double` |
| `uint TickColor { get; set; }` | `uint` |
| `TsgcGaugeTickPlacement TickPlacement { get; set; }` | `TsgcGaugeTickPlacement` |
| `bool Visible { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `TsgcCustomGauge Gauge()` | [TsgcCustomGauge](TsgcCustomGauge.md) |
| `double MajorStep()` | `double` |
| `double ValueToRatio(double aValue)` | `double` |

