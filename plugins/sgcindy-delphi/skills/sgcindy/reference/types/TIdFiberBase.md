# TIdFiberBase

kind: class
unit: IdFiber

## Properties

| Delphi | Type |
| --- | --- |
| `Name: string` | `string` |
| `PriorFiber: TIdFiberBase (read-only)` | [TIdFiberBase](./TIdFiberBase.md) |
| `Handle: Pointer (read-only)` | `Pointer` |

## Methods

```pascal
procedure CheckRunnable;
class function HaveFiberSupport: Boolean;
procedure SwitchTo(AFiber: TIdFiberBase);
```

