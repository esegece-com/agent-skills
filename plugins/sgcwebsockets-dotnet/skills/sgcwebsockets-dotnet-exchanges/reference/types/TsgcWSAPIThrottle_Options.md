# TsgcWSAPIThrottle_Options

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool AsyncResubscribe { get; set; }` | `bool` |
| `bool Enabled { get; set; }` | `bool` |
| `int IntervalMs { get; set; }` | `int` |
| `int MaxMessages { get; set; }` | `int` |
| `bool PaceBatch { get; set; }` | `bool` |
| `bool PaceResubscribe { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Acquire()` | `void` |
| `void Assign(TsgcWSAPIThrottle_Options aSource)` | `void` |
| `void Reset()` | `void` |
| `bool TryAcquire(out int aWaitMs)` | `bool` |

