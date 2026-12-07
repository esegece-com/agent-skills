# TsgcGRPCMethodConfig

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool HasRetryPolicy { get; set; }` | `bool` |
| `int MaxRequestMessageBytes { get; set; }` | `int` |
| `int MaxResponseMessageBytes { get; set; }` | `int` |
| `TsgcGRPCRetryPolicyConfig RetryPolicy { get; }` | `TsgcGRPCRetryPolicyConfig` |
| `int Timeout { get; set; }` | `int` |
| `bool WaitForReady { get; set; }` | `bool` |
| `bool WaitForReadySet { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddName(string aService, string aMethod)` | `void` |
| `bool MatchesMethod(string aService, string aMethod)` | `bool` |

