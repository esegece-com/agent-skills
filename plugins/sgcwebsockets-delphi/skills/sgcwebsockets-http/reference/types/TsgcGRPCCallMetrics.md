# TsgcGRPCCallMetrics

kind: class
unit: sgcGRPC_OpenTelemetry

## Properties

| Delphi | Type |
| --- | --- |
| `Service: string` | `string` |
| `Method: string` | `string` |
| `StartTime: TDateTime (read-only)` | `TDateTime` |
| `EndTime: TDateTime (read-only)` | `TDateTime` |
| `DurationMs: Int64 (read-only)` | `Int64` |
| `StatusCode: TsgcGRPCStatusCode` | [TsgcGRPCStatusCode](./TsgcGRPCStatusCode.md) |
| `RequestSize: Int64` | `Int64` |
| `ResponseSize: Int64` | `Int64` |
| `Attempt: Integer` | `Integer` |
| `Error: string` | `string` |

## Methods

```pascal
procedure Start;
procedure Stop(aStatusCode: TsgcGRPCStatusCode);
function IsSuccess: Boolean;
```

