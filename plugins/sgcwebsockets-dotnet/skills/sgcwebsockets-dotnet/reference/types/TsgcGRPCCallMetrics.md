# TsgcGRPCCallMetrics

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Attempt { get; set; }` | `int` |
| `long DurationMs { get; }` | `long` |
| `DateTime EndTime { get; }` | `DateTime` |
| `string Error { get; set; }` | `string` |
| `string Method { get; set; }` | `string` |
| `long RequestSize { get; set; }` | `long` |
| `long ResponseSize { get; set; }` | `long` |
| `string Service { get; set; }` | `string` |
| `DateTime StartTime { get; }` | `DateTime` |
| `TsgcGRPCStatusCode StatusCode { get; set; }` | [TsgcGRPCStatusCode](TsgcGRPCStatusCode.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool IsSuccess()` | `bool` |
| `void Start()` | `void` |
| `void Stop(TsgcGRPCStatusCode aStatusCode)` | `void` |

