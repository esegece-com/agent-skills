# TIdCustomHTTPServer

kind: class
unit: sgcIdCustomHTTPServer

## Properties

| Delphi | Type |
| --- | --- |
| `MIMETable: TIdThreadSafeMimeTable (read-only)` | `TIdThreadSafeMimeTable` |
| `SessionList: TIdHTTPCustomSessionList` | `TIdHTTPCustomSessionList` |
| `SingleRequestPerExecute: Boolean` | `Boolean` |
| `AutoStartSession: boolean` | `boolean` |
| `DefaultPort: TIdPort` | `TIdPort` |
| `KeepAlive: Boolean` | `Boolean` |
| `MaximumHeaderLineCount: Integer` | `Integer` |
| `MaxRequestBodySize: Int64` | `Int64` |
| `MaxHeaderTotalSize: Integer` | `Integer` |
| `RequestReadTimeout: Integer` | `Integer` |
| `StrictRequestParsing: Boolean` | `Boolean` |
| `ParseParams: boolean` | `boolean` |
| `ServerSoftware: string` | `string` |
| `SessionState: Boolean` | `Boolean` |
| `SessionTimeOut: Integer` | `Integer` |
| `SessionIDCookieName: string` | `string` |
| `Contexts: TIdContextThreadList (read-only)` | `TIdContextThreadList` |
| `ContextClass: TIdServerContextClass` | `TIdServerContextClass` |
| `ImplicitIOHandler: Boolean (read-only)` | `Boolean` |
| `ImplicitScheduler: Boolean (read-only)` | `Boolean` |
| `Active: Boolean` | `Boolean` |
| `Bindings: TIdSocketHandles` | `TIdSocketHandles` |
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
| `OnCommandError: TIdHTTPCommandError` | `TIdHTTPCommandError` |
| `OnCommandOther: TIdHTTPCommandEvent` | `TIdHTTPCommandEvent` |
| `OnCreateSession: TIdHTTPCreateSession` | `TIdHTTPCreateSession` |
| `OnInvalidSession: TIdHTTPInvalidSessionEvent` | `TIdHTTPInvalidSessionEvent` |
| `OnHeadersAvailable: TIdHTTPHeadersAvailableEvent` | `TIdHTTPHeadersAvailableEvent` |
| `OnHeadersBlocked: TIdHTTPHeadersBlockedEvent` | `TIdHTTPHeadersBlockedEvent` |
| `OnHeaderExpectations: TIdHTTPHeaderExpectationsEvent` | `TIdHTTPHeaderExpectationsEvent` |
| `OnParseAuthentication: TIdHTTPParseAuthenticationEvent` | `TIdHTTPParseAuthenticationEvent` |
| `OnQuerySSLPort: TIdHTTPQuerySSLPortEvent` | `TIdHTTPQuerySSLPortEvent` |
| `OnSessionStart: TIdHTTPSessionStartEvent` | `TIdHTTPSessionStartEvent` |
| `OnSessionEnd: TIdHTTPSessionEndEvent` | `TIdHTTPSessionEndEvent` |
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
function CreateSession(AContext:TIdContext; HTTPResponse: TIdHTTPResponseInfo; HTTPRequest: TIdHTTPRequestInfo): TIdHTTPSession;
function EndSession(const SessionName: String; const RemoteIP: String = ''): Boolean;
procedure StartListening;
procedure StopListening;
procedure BeginWork(AWorkMode: TWorkMode; const ASize: Int64 = 0);
procedure DoWork(AWorkMode: TWorkMode; const ACount: Int64);
procedure EndWork(AWorkMode: TWorkMode);
procedure RemoveFreeNotification(AComponent: TComponent);
```

