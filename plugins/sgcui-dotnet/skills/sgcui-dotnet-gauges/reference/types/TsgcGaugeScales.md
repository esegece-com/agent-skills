# TsgcGaugeScales

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcCustomGauge Gauge { get; }` | [TsgcCustomGauge](TsgcCustomGauge.md) |
| `TsgcGaugeScale this[int Index] { get; set; }` | [TsgcGaugeScale](TsgcGaugeScale.md) |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcGaugeScale Add()` | [TsgcGaugeScale](TsgcGaugeScale.md) |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `void EndUpdate()` | `void` |
| `int IndexOf(TsgcGaugeCollectionItem aItem)` | `int` |

