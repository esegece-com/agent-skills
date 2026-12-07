# TsgcRateLimitRuleItem

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Enabled { get; set; }` | `bool` |
| `int MaxRequests { get; set; }` | `int` |
| `string Name { get; set; }` | `string` |
| `string Pattern { get; set; }` | `string` |
| `TsgcRateLimitStrategy Strategy { get; set; }` | [TsgcRateLimitStrategy](TsgcRateLimitStrategy.md) |
| `int WindowSec { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcRateLimitRuleItem aSource)` | `void` |
| `string GetDisplayName()` | `string` |

