# TsgcWSAPIServer_WebPush

unit: sgcWebSocket_Server_APIs
Edition: Enterprise

Add `sgcWebSocket_Server_APIs` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `WebPush: TsgcWSWebPush_Options` | [TsgcWSWebPush_Options](../types/TsgcWSWebPush_Options.md) | `__property TsgcWSWebPush_Options * WebPush;` | Options container for Web Push configuration: VAPID keys, client TLS/log settings and the built-in HTTP endpoints served by the component. |
| `Server: TsgcWSComponent_Server` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | `__property TsgcWSComponent_Server * Server;` | WebSocket/HTTP server this API component is attached to; its HTTP listener is used to serve the Web Push endpoints (subscription, service worker, VAPID public key). |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string that returns the sgcWebSockets library version compiled into the component. |
| `Subscriptions: TsgcWebPushSubscriptions` | [TsgcWebPushSubscriptions](../types/TsgcWebPushSubscriptions.md) | `__property TsgcWebPushSubscriptions * Subscriptions;` |  |
| `RawMessages: Boolean` | `Boolean` | `__property bool RawMessages;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnWebPushSubscription: TsgcWSWebPushSubscription` | [TsgcWSWebPushSubscription](../types/TsgcWSWebPushSubscription.md) | `__property TsgcWSWebPushSubscription OnWebPushSubscription;` | Fires when a browser POSTs to the Subscription endpoint after calling PushManager.subscribe(); receive the endpoint, p256dh key and auth secret to persist server-side. |
| `OnWebPushUnsubscription: TsgcWSWebPushUnsubscription` | [TsgcWSWebPushUnsubscription](../types/TsgcWSWebPushUnsubscription.md) | `__property TsgcWSWebPushUnsubscription OnWebPushUnsubscription;` | Fires when a browser POSTs to the Unsubscription endpoint (PushManager.unsubscribe() or service-worker change); use it to remove the subscription from your persistent store. |
| `OnWebPushSendNotificationException: TsgcWSWebPushSendNotificationException` | [TsgcWSWebPushSendNotificationException](../types/TsgcWSWebPushSendNotificationException.md) | `__property TsgcWSWebPushSendNotificationException OnWebPushSendNotificationException;` | Fires when an exception is raised while POSTing a notification to the push service (typical causes: 400 Bad Request, 404/410 Gone for expired endpoints, TLS or network failures). |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` |  |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` |  |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` |  |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` |  |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |  |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` |  |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure SendNotification(const aSubscription : TsgcHTTP_API_WebPush_PushSubscription; const aMessage: TsgcWebPushMessage);
procedure BroadcastNotification(const aMessage : TsgcWebPushMessage);
procedure KeepAlive(const aConnection: TsgcWSConnection; const aMessage: string);
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall SendNotification(TsgcHTTP_API_WebPush_PushSubscription * const aSubscription, TsgcWebPushMessage * const aMessage);
void __fastcall BroadcastNotification(TsgcWebPushMessage * const aMessage);
void __fastcall KeepAlive(TsgcWSConnection * const aConnection, const UnicodeString aMessage);
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `SendNotification` | Encrypts and POSTs a Web Push notification to a single subscription endpoint using the configured VAPID credentials. |
| `BroadcastNotification` | Sends the same notification to every subscription currently held in the internal Subscriptions list. |
| `KeepAlive` | Inherited helper that writes a keepalive/ping frame to a single WebSocket connection so idle links stay open through proxies. |

