# TsgcRateLimitStats

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int ActiveKeys { get; set; }` | `int` |
| `long TotalQuotaExceeded { get; set; }` | `long` |
| `long TotalRequests { get; set; }` | `long` |
| `long TotalThrottled { get; set; }` | `long` |
| `long Uptime { get; }` | `long` |

## Methods

| Method | Returns |
| --- | --- |
| `long GetUptime()` | `long` |
| `void IncrementQuotaExceeded()` | `void` |
| `void IncrementRequests()` | `void` |
| `void IncrementThrottled()` | `void` |
| `void Reset()` | `void` |
| `void SetActiveKeys(int aValue)` | `void` |

