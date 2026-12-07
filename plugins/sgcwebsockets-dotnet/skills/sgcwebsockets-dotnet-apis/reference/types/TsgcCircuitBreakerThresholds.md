# TsgcCircuitBreakerThresholds

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Enabled { get; set; }` | `bool` |
| `int FailureCount { get; set; }` | `int` |
| `int FailureRatePercent { get; set; }` | `int` |
| `int MinCalls { get; set; }` | `int` |
| `int SlowCallDurationMs { get; set; }` | `int` |
| `int SlowCallRatePercent { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcCircuitBreakerThresholds aSource)` | `void` |

