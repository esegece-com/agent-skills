# TIdTCPClient

kind: class
unit: IdTCPClient

## Properties

| Delphi | Type |
| --- | --- |
| `BoundIP: string` | `string` |
| `BoundPort: TIdPort` | `TIdPort` |
| `ConnectTimeout: Integer` | `Integer` |
| `Host: string` | `string` |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](./TIdIPVersion.md) |
| `Port: TIdPort` | `TIdPort` |
| `ReadTimeout: Integer` | `Integer` |
| `ReuseSocket: TIdReuseSocket` | [TIdReuseSocket](./TIdReuseSocket.md) |
| `UseNagle: Boolean` | `Boolean` |
| `BoundPortMax: TIdPort` | `TIdPort` |
| `BoundPortMin: TIdPort` | `TIdPort` |
| `LingerState: Integer` | `Integer` |
| `Greeting: TIdReply` | [TIdReply](./TIdReply.md) |
| `LastCmdResult: TIdReply (read-only)` | [TIdReply](./TIdReply.md) |
| `ManagedIOHandler: Boolean` | `Boolean` |
| `Socket: TIdIOHandlerSocket (read-only)` | [TIdIOHandlerSocket](./TIdIOHandlerSocket.md) |
| `Intercept: TIdConnectionIntercept` | [TIdConnectionIntercept](./TIdConnectionIntercept.md) |
| `IOHandler: TIdIOHandler` | [TIdIOHandler](./TIdIOHandler.md) |
| `WorkTarget: TIdComponent` | [TIdComponent](./TIdComponent.md) |
| `Version: string (read-only)` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnBeforeBind: TNotifyEvent` | `TNotifyEvent` |
| `OnAfterBind: TNotifyEvent` | `TNotifyEvent` |
| `OnSocketAllocated: TNotifyEvent` | `TNotifyEvent` |
| `OnConnected: TNotifyEvent` | `TNotifyEvent` |
| `OnDisconnected: TNotifyEvent` | `TNotifyEvent` |
| `OnWork: TWorkEvent` | [TWorkEvent](./TWorkEvent.md) |
| `OnWorkBegin: TWorkBeginEvent` | [TWorkBeginEvent](./TWorkBeginEvent.md) |
| `OnWorkEnd: TWorkEndEvent` | [TWorkEndEvent](./TWorkEndEvent.md) |
| `OnStatus: TIdStatusEvent` | [TIdStatusEvent](./TIdStatusEvent.md) |

## Methods

```pascal
procedure Connect;
procedure Connect(const AHost: string);
procedure Connect(const AHost: string; const APort: TIdPort);
function ConnectAndGetAll: string;
procedure CreateIOHandler(ABaseType: TIdIOHandlerClass = nil);
procedure CheckForGracefulDisconnect(ARaiseExceptionIfDisconnected: Boolean = True);
function CheckResponse(const AResponse: Int16; const AAllowedResponses: array of Int16): Int16;
function CheckResponse(const AResponse, AAllowedResponse: string): string;
function Connected: Boolean;
procedure Disconnect;
procedure Disconnect(ANotifyPeer: Boolean);
procedure DisconnectNotifyPeer;
procedure GetInternalResponse(AEncoding: IIdTextEncoding = nil);
function GetResponse(const AAllowedResponse: Int16 = -1; AEncoding: IIdTextEncoding = nil): Int16;
function GetResponse(const AAllowedResponses: array of Int16; AEncoding: IIdTextEncoding = nil): Int16;
function GetResponse(const AAllowedResponse: string; AEncoding: IIdTextEncoding = nil): string;
procedure RaiseExceptionForLastCmdResult;
procedure RaiseExceptionForLastCmdResult(AException: TClassIdException);
function SendCmd(AOut: string; const AResponse: Int16 = -1; AEncoding: IIdTextEncoding = nil): Int16;
function SendCmd(AOut: string; const AResponse: array of Int16; AEncoding: IIdTextEncoding = nil): Int16;
function SendCmd(AOut: string; const AResponse: string; AEncoding: IIdTextEncoding = nil): string;
procedure WriteHeader(AHeader: TStrings);
procedure WriteRFCStrings(AStrings: TStrings);
procedure BeginWork(AWorkMode: TWorkMode; const ASize: Int64 = 0);
procedure DoWork(AWorkMode: TWorkMode; const ACount: Int64);
procedure EndWork(AWorkMode: TWorkMode);
procedure RemoveFreeNotification(AComponent: TComponent);
```

