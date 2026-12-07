# TsgcRateLimitResult

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Allowed { get; set; }` | `bool` |
| `string Reason { get; set; }` | `string` |
| `int Remaining { get; set; }` | `int` |
| `int RetryAfterSec { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `bool Equals(TsgcRateLimitResult other)` | `bool` |
| `bool Equals(object obj)` | `bool` |
| `int GetHashCode()` | `int` |

