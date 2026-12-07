# TsgcHTTPRateLimit_Options

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcHTTPRateLimitBehavior Behavior { get; set; }` | [TsgcHTTPRateLimitBehavior](TsgcHTTPRateLimitBehavior.md) |
| `bool Enabled { get; set; }` | `bool` |
| `int IntervalMs { get; set; }` | `int` |
| `int MaxRequests { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Acquire()` | `void` |
| `void Assign(TsgcHTTPRateLimit_Options aSource)` | `void` |
| `void Reset()` | `void` |

