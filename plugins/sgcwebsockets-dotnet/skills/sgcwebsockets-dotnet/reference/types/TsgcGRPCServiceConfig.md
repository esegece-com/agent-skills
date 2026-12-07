# TsgcGRPCServiceConfig

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string LoadBalancingPolicy { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `TsgcGRPCMethodConfig FindMethodConfig(string aService, string aMethod)` | [TsgcGRPCMethodConfig](TsgcGRPCMethodConfig.md) |
| `TsgcGRPCMethodConfig GetMethodConfig(int aIndex)` | [TsgcGRPCMethodConfig](TsgcGRPCMethodConfig.md) |
| `void LoadFromJSON(string aJSON)` | `void` |
| `int MethodConfigCount()` | `int` |

