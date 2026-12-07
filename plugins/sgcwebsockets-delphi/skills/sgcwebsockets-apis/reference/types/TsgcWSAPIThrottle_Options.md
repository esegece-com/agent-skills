# TsgcWSAPIThrottle_Options

kind: class
unit: sgcWebSocket_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `AsyncResubscribe: Boolean` | `Boolean` |
| `Enabled: Boolean` | `Boolean` |
| `IntervalMs: Integer` | `Integer` |
| `MaxMessages: Integer` | `Integer` |
| `PaceBatch: Boolean` | `Boolean` |
| `PaceResubscribe: Boolean` | `Boolean` |

## Methods

```pascal
procedure Assign(aSource: TPersistent);
procedure Acquire;
function TryAcquire(var aWaitMs: Integer): Boolean;
procedure Reset;
```

