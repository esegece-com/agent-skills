# TIdBlockCipherIntercept

kind: class
unit: IdBlockCipherIntercept

## Properties

| Delphi | Type |
| --- | --- |
| `BlockSize: Integer` | `Integer` |
| `Connection: TComponent (read-only)` | `TComponent` |
| `IsClient: Boolean (read-only)` | `Boolean` |
| `DataObject: TObject` | `TObject` |
| `DataValue: PtrInt` | `PtrInt` |
| `Data: TObject` | `TObject` |
| `Intercept: TIdConnectionIntercept` | [TIdConnectionIntercept](./TIdConnectionIntercept.md) |
| `Version: string (read-only)` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnConnect: TIdInterceptNotifyEvent` | [TIdInterceptNotifyEvent](./TIdInterceptNotifyEvent.md) |
| `OnDisconnect: TIdInterceptNotifyEvent` | [TIdInterceptNotifyEvent](./TIdInterceptNotifyEvent.md) |
| `OnReceive: TIdInterceptStreamEvent` | [TIdInterceptStreamEvent](./TIdInterceptStreamEvent.md) |
| `OnSend: TIdInterceptStreamEvent` | [TIdInterceptStreamEvent](./TIdInterceptStreamEvent.md) |

## Methods

```pascal
procedure Receive(var VBuffer: TIdBytes);
procedure Send(var VBuffer: TIdBytes);
procedure CopySettingsFrom (ASrcBlockCipherIntercept: TIdBlockCipherIntercept);
procedure Connect(AConnection: TComponent);
procedure Disconnect;
procedure RemoveFreeNotification(AComponent: TComponent);
```

