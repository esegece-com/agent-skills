# TIdWorkOpUnit

kind: class
unit: IdWorkOpUnit

## Properties

| Delphi | Type |
| --- | --- |
| `Completed: Boolean (read-only)` | `Boolean` |
| `Fiber: TIdFiber` | [TIdFiber](./TIdFiber.md) |
| `IOHandler: TIdIOHandlerSocket` | [TIdIOHandlerSocket](./TIdIOHandlerSocket.md) |
| `SocketHandle: TIdStackSocketHandle` | `TIdStackSocketHandle` |
| `TimeOutAt: integer` | `integer` |
| `TimedOut: boolean` | `boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnCompleted: TOnWorkOpUnitCompleted` | [TOnWorkOpUnitCompleted](./TOnWorkOpUnitCompleted.md) |

## Methods

```pascal
procedure Complete;
procedure MarkComplete;
procedure Process( AOverlapped: PIdOverlapped; AByteCount: Integer );
procedure RaiseException;
procedure Start;
```

