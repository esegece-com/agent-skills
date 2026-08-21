# TIdCustomTCPServer

kind: class
unit: IdCustomTCPServer

## Properties

| Delphi | Type |
| --- | --- |
| `Contexts: TIdContextThreadList (read-only)` | `TIdContextThreadList` |
| `ContextClass: TIdServerContextClass` | `TIdServerContextClass` |
| `ImplicitIOHandler: Boolean (read-only)` | `Boolean` |
| `ImplicitScheduler: Boolean (read-only)` | `Boolean` |
| `Active: Boolean` | `Boolean` |
| `Bindings: TIdSocketHandles` | `TIdSocketHandles` |
| `DefaultPort: TIdPort` | `TIdPort` |
| `Intercept: TIdServerIntercept` | `TIdServerIntercept` |
| `IOHandler: TIdServerIOHandler` | `TIdServerIOHandler` |
| `ListenQueue: integer` | `integer` |
| `MaxConnections: Integer` | `Integer` |
| `ReuseSocket: TIdReuseSocket` | `TIdReuseSocket` |
| `UseNagle: boolean` | `boolean` |
| `TerminateWaitTime: Integer` | `Integer` |
| `Scheduler: TIdScheduler` | `TIdScheduler` |
| `WorkTarget: TIdComponent` | `TIdComponent` |
| `Version: string (read-only)` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnBeforeBind: TIdSocketHandleEvent` | `TIdSocketHandleEvent` |
| `OnAfterBind: TNotifyEvent` | `TNotifyEvent` |
| `OnBeforeListenerRun: TIdNotifyThreadEvent` | `TIdNotifyThreadEvent` |
| `OnContextCreated: TIdServerThreadEvent` | `TIdServerThreadEvent` |
| `OnConnect: TIdServerThreadEvent` | `TIdServerThreadEvent` |
| `OnDisconnect: TIdServerThreadEvent` | `TIdServerThreadEvent` |
| `OnException: TIdServerThreadExceptionEvent` | `TIdServerThreadExceptionEvent` |
| `OnListenException: TIdListenExceptionEvent` | `TIdListenExceptionEvent` |
| `OnStatus: TIdStatusEvent` | `TIdStatusEvent` |

## Methods

```pascal
procedure StartListening;
procedure StopListening;
procedure BeginWork(AWorkMode: TWorkMode; const ASize: Int64 = 0);
procedure DoWork(AWorkMode: TWorkMode; const ACount: Int64);
procedure EndWork(AWorkMode: TWorkMode);
procedure RemoveFreeNotification(AComponent: TComponent);
```

