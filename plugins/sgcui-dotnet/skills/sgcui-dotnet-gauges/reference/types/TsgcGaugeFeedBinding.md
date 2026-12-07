# TsgcGaugeFeedBinding

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcGaugeFeedBindings Collection { get; }` | [TsgcGaugeFeedBindings](TsgcGaugeFeedBindings.md) |
| `string EventName { get; set; }` | `string` |
| `string FilterPath { get; set; }` | `string` |
| `string FilterValue { get; set; }` | `string` |
| `object Gauge { get; set; }` | `object` |
| `TsgcCustomGauge GaugeModel { get; set; }` | [TsgcCustomGauge](TsgcCustomGauge.md) |
| `int Index { get; }` | `int` |
| `int PointerIndex { get; set; }` | `int` |
| `TsgcGaugeFeedSource Source { get; }` | [TsgcGaugeFeedSource](TsgcGaugeFeedSource.md) |
| `string Topic { get; set; }` | `string` |
| `List<string> ValueMap { get; set; }` | `List<string>` |
| `string ValuePath { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object aSource)` | `void` |
| `TsgcCustomGauge ResolveGauge()` | [TsgcCustomGauge](TsgcCustomGauge.md) |
| `string ToString()` | `string` |

