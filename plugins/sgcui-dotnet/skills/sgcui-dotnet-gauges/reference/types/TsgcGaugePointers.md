# TsgcGaugePointers

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcCustomGauge Gauge { get; }` | [TsgcCustomGauge](TsgcCustomGauge.md) |
| `TsgcGaugePointer this[int Index] { get; set; }` | [TsgcGaugePointer](TsgcGaugePointer.md) |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcGaugePointer Add()` | [TsgcGaugePointer](TsgcGaugePointer.md) |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `void EndUpdate()` | `void` |
| `int IndexOf(TsgcGaugeCollectionItem aItem)` | `int` |

