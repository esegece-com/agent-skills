# TIdContext

kind: class
unit: sgcIdContext

## Properties

| Delphi | Type |
| --- | --- |
| `Binding: TIdSocketHandle (read-only)` | [TIdSocketHandle](./TIdSocketHandle.md) |
| `Connection: TIdTCPConnection (read-only)` | [TIdTCPConnection](./TIdTCPConnection.md) |
| `BeforeRunDone: Boolean (read-only)` | `Boolean` |
| `DataObject: TObject` | `TObject` |
| `DataValue: PtrInt` | `PtrInt` |
| `Data: TObject` | `TObject` |
| `Yarn: TIdYarn (read-only)` | [TIdYarn](./TIdYarn.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnAfterRun: TIdContextEvent` | [TIdContextEvent](./TIdContextEvent.md) |
| `OnBeforeRun: TIdContextEvent` | [TIdContextEvent](./TIdContextEvent.md) |
| `OnRun: TIdContextRun` | [TIdContextRun](./TIdContextRun.md) |
| `OnException: TIdContextExceptionEvent` | [TIdContextExceptionEvent](./TIdContextExceptionEvent.md) |

## Methods

```pascal
procedure RemoveFromList;
procedure DoAfterRun;
procedure DoBeforeRun;
function DoRun: Boolean;
procedure DoException(AException: Exception);
```

