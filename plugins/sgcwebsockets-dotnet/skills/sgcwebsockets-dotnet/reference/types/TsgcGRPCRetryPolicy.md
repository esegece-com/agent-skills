# TsgcGRPCRetryPolicy

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `double BackoffMultiplier { get; set; }` | `double` |
| `bool Enabled { get; set; }` | `bool` |
| `int InitialBackoff { get; set; }` | `int` |
| `int MaxAttempts { get; set; }` | `int` |
| `int MaxBackoff { get; set; }` | `int` |
| `TsgcGRPCStatusCodes RetryableStatusCodes { get; set; }` | [TsgcGRPCStatusCodes](TsgcGRPCStatusCodes.md) |
| `TsgcGRPCRetryThrottling Throttling { get; set; }` | [TsgcGRPCRetryThrottling](TsgcGRPCRetryThrottling.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcGRPCRetryPolicy aSource)` | `void` |
| `int CalculateBackoff(int aAttempt)` | `int` |
| `bool IsRetryableStatus(TsgcGRPCStatusCode aCode)` | `bool` |

