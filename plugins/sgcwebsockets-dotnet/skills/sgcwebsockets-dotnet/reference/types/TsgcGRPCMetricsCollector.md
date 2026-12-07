# TsgcGRPCMetricsCollector

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Enabled { get; set; }` | `bool` |
| `long TotalCalls { get; }` | `long` |
| `long TotalFailedCalls { get; }` | `long` |

## Events

| Event | Handler |
| --- | --- |
| `OnCallCompleted` | [TsgcGRPCCallCompletedEvent](TsgcGRPCCallCompletedEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `TsgcGRPCMethodStats GetMethodStats(string aService, string aMethod)` | [TsgcGRPCMethodStats](TsgcGRPCMethodStats.md) |
| `TsgcGRPCMethodStats GetMethodStatsByIndex(int aIndex)` | [TsgcGRPCMethodStats](TsgcGRPCMethodStats.md) |
| `double GetOverallSuccessRate()` | `double` |
| `double GetTotalAverageDurationMs()` | `double` |
| `int MethodStatsCount()` | `int` |
| `void RecordCall(TsgcGRPCCallMetrics aMetrics)` | `void` |

