# TIdTelnetReadThread

kind: class
unit: IdTelnet

## Properties

| Delphi | Type |
| --- | --- |
| `Client: TIdTelnet (read-only)` | [TIdTelnet](./TIdTelnet.md) |
| `DataObject: TObject` | `TObject` |
| `DataValue: PtrInt` | `PtrInt` |
| `Data: TObject` | `TObject` |
| `Loop: Boolean` | `Boolean` |
| `Name: string` | `string` |
| `ReturnValue: Integer` | `Integer` |
| `StopMode: TIdThreadStopMode` | [TIdThreadStopMode](./TIdThreadStopMode.md) |
| `Stopped: Boolean (read-only)` | `Boolean` |
| `Terminated: Boolean (read-only)` | `Boolean` |
| `TerminatingException: string (read-only)` | `string` |
| `TerminatingExceptionClass: TClass (read-only)` | `TClass` |
| `Yarn: TIdYarn` | [TIdYarn](./TIdYarn.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnException: TIdExceptionThreadEvent` | [TIdExceptionThreadEvent](./TIdExceptionThreadEvent.md) |
| `OnStopped: TIdNotifyThreadEvent` | [TIdNotifyThreadEvent](./TIdNotifyThreadEvent.md) |

## Methods

```pascal
procedure Start;
procedure Stop;
procedure Synchronize(Method: TThreadMethod);
procedure Synchronize(Method: TThreadProcedure);
procedure Terminate;
procedure TerminateAndWaitFor;
```

