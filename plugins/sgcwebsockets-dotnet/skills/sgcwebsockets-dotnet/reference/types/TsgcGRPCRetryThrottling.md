# TsgcGRPCRetryThrottling

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int MaxTokens { get; set; }` | `int` |
| `double TokenRatio { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `bool AllowRetry()` | `bool` |
| `void Assign(TsgcGRPCRetryThrottling aSource)` | `void` |
| `void OnFailure()` | `void` |
| `void OnSuccess()` | `void` |

