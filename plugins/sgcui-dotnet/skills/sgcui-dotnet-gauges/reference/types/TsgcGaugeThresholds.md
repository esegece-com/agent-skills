# TsgcGaugeThresholds

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcCustomGauge Gauge { get; }` | [TsgcCustomGauge](TsgcCustomGauge.md) |
| `TsgcGaugeThreshold this[int Index] { get; set; }` | [TsgcGaugeThreshold](TsgcGaugeThreshold.md) |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcGaugeThreshold Add()` | [TsgcGaugeThreshold](TsgcGaugeThreshold.md) |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `void EndUpdate()` | `void` |
| `int IndexOf(TsgcGaugeCollectionItem aItem)` | `int` |

