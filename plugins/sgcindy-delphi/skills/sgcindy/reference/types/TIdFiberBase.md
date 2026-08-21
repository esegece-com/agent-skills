# TIdFiberBase

kind: class
unit: IdFiber

## Properties

| Delphi | Type |
| --- | --- |
| `Name: string` | `string` |
| `PriorFiber: TIdFiberBase (read-only)` | `TIdFiberBase` |
| `Handle: Pointer (read-only)` | `Pointer` |

## Methods

```pascal
procedure CheckRunnable;
procedure SwitchTo(AFiber: TIdFiberBase);
```

