# TsgcGRPCMethodStats

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `long FailedCalls { get; }` | `long` |
| `DateTime LastCallTime { get; }` | `DateTime` |
| `long MaxDurationMs { get; }` | `long` |
| `string Method { get; }` | `string` |
| `long MinDurationMs { get; }` | `long` |
| `string Service { get; }` | `string` |
| `long SuccessCalls { get; }` | `long` |
| `long TotalCalls { get; }` | `long` |
| `long TotalDurationMs { get; }` | `long` |
| `long TotalRequestBytes { get; }` | `long` |
| `long TotalResponseBytes { get; }` | `long` |

## Methods

| Method | Returns |
| --- | --- |
| `double GetAverageDurationMs()` | `double` |
| `long GetStatusCount(TsgcGRPCStatusCode aCode)` | `long` |
| `double GetSuccessRate()` | `double` |
| `void RecordCall(TsgcGRPCCallMetrics aMetrics)` | `void` |

