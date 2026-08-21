# TsgcGRPCMethodConfig

kind: class
unit: sgcGRPC_ServiceConfig

## Properties

| Delphi | Type |
| --- | --- |
| `WaitForReady: Boolean` | `Boolean` |
| `WaitForReadySet: Boolean` | `Boolean` |
| `Timeout: Integer` | `Integer` |
| `MaxRequestMessageBytes: Integer` | `Integer` |
| `MaxResponseMessageBytes: Integer` | `Integer` |
| `RetryPolicy: TsgcGRPCRetryPolicyConfig (read-only)` | [TsgcGRPCRetryPolicyConfig](./TsgcGRPCRetryPolicyConfig.md) |
| `HasRetryPolicy: Boolean` | `Boolean` |

## Methods

```pascal
procedure AddName(const aService: string; const aMethod: string = '');
function MatchesMethod(const aService, aMethod: string): Boolean;
```

