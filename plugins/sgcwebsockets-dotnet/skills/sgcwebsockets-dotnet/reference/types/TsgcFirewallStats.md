# TsgcFirewallStats

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int ActiveConnections { get; }` | `int` |
| `long TotalBlocked { get; }` | `long` |
| `long TotalConnections { get; }` | `long` |
| `long TotalMessages { get; }` | `long` |
| `long TotalViolations { get; }` | `long` |

## Methods

| Method | Returns |
| --- | --- |
| `void DecrementConnections()` | `void` |
| `long GetViolationCount(TsgcFirewallViolationType aType)` | `long` |
| `void IncrementBlocked()` | `void` |
| `void IncrementConnections()` | `void` |
| `void IncrementMessages()` | `void` |
| `void IncrementViolation(TsgcFirewallViolationType aType)` | `void` |
| `void Reset()` | `void` |

