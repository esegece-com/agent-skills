# TIdTask

kind: class
unit: IdTask

## Properties

| Delphi | Type |
| --- | --- |
| `BeforeRunDone: Boolean (read-only)` | `Boolean` |
| `DataObject: TObject` | `TObject` |
| `DataValue: PtrInt` | `PtrInt` |
| `Data: TObject` | `TObject` |
| `Yarn: TIdYarn (read-only)` | [TIdYarn](./TIdYarn.md) |

## Methods

```pascal
procedure DoAfterRun;
procedure DoBeforeRun;
function DoRun: Boolean;
procedure DoException(AException: Exception);
```

