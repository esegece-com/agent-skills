# TsgcGRPCMethodStats

kind: class
unit: sgcGRPC_OpenTelemetry

## Properties

| Delphi | Type |
| --- | --- |
| `Service: string (read-only)` | `string` |
| `Method: string (read-only)` | `string` |
| `TotalCalls: Int64 (read-only)` | `Int64` |
| `SuccessCalls: Int64 (read-only)` | `Int64` |
| `FailedCalls: Int64 (read-only)` | `Int64` |
| `TotalDurationMs: Int64 (read-only)` | `Int64` |
| `MinDurationMs: Int64 (read-only)` | `Int64` |
| `MaxDurationMs: Int64 (read-only)` | `Int64` |
| `TotalRequestBytes: Int64 (read-only)` | `Int64` |
| `TotalResponseBytes: Int64 (read-only)` | `Int64` |
| `LastCallTime: TDateTime (read-only)` | `TDateTime` |

## Methods

```pascal
procedure RecordCall(const aMetrics: TsgcGRPCCallMetrics);
function GetAverageDurationMs: Double;
function GetSuccessRate: Double;
function GetStatusCount(aCode: TsgcGRPCStatusCode): Int64;
```

