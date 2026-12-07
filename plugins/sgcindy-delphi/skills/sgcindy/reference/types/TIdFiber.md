# TIdFiber

kind: class
unit: IdFiber

## Properties

| Delphi | Type |
| --- | --- |
| `FatalExceptionOccurred: Boolean (read-only)` | `Boolean` |
| `Finished: Boolean (read-only)` | `Boolean` |
| `Loop: Boolean` | `Boolean` |
| `Started: Boolean (read-only)` | `Boolean` |
| `Stopped: Boolean (read-only)` | `Boolean` |
| `ParentFiber: TIdFiberBase` | [TIdFiberBase](./TIdFiberBase.md) |
| `Yarn: TIdYarn` | [TIdYarn](./TIdYarn.md) |
| `Name: string` | `string` |
| `PriorFiber: TIdFiberBase (read-only)` | [TIdFiberBase](./TIdFiberBase.md) |
| `Handle: Pointer (read-only)` | `Pointer` |

## Methods

```pascal
procedure CheckRunnable;
procedure RaiseFatalException;
procedure Relinquish;
procedure SetRelinquishHandler(AValue: TIdFiberRelinquishEvent);
procedure Stop;
procedure Yield;
class function HaveFiberSupport: Boolean;
procedure SwitchTo(AFiber: TIdFiberBase);
```

