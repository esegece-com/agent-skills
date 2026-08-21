# TsgcGRPCRetryPolicyConfig

kind: class
unit: sgcGRPC_ServiceConfig

## Properties

| Delphi | Type |
| --- | --- |
| `MaxAttempts: Integer` | `Integer` |
| `InitialBackoffMs: Integer` | `Integer` |
| `MaxBackoffMs: Integer` | `Integer` |
| `BackoffMultiplier: Double` | `Double` |
| `RetryableStatusCodes: TStringList (read-only)` | `TStringList` |

## Methods

```pascal
procedure Assign(aSource: TPersistent);
function IsRetryableStatus(aCode: TsgcGRPCStatusCode): Boolean;
```

