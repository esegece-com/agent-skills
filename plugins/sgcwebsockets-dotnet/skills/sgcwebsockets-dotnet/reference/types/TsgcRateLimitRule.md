# TsgcRateLimitRule

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Enabled { get; set; }` | `bool` |
| `int MaxRequests { get; set; }` | `int` |
| `TsgcRateLimitStrategy Strategy { get; set; }` | [TsgcRateLimitStrategy](TsgcRateLimitStrategy.md) |
| `int WindowSec { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcRateLimitRule aSource)` | `void` |

