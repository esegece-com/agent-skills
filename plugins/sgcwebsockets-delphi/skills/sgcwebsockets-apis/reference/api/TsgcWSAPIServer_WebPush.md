# TsgcWSAPIServer_WebPush

unit: sgcWebSocket_Server_APIs
Edition: Enterprise

Add `sgcWebSocket_Server_APIs` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcWSAPIServer_WebPush component.

**TsgcWSServer_API_WebPush** is a component that provides functionality for handling WebPush subscriptions. WebPush is a protocol for delivering real-time notifications to web applications that run in the browser. This component can be used to manage subscriptions and send notifications to subscribed clients. Find below the properties, events, and methods provided by TsgcWSServer_API_WebPush class, along with code examples that demonstrate how to use them.

### Configuration

1. **Attach a TsgcWSServer_API_WebPush** to a WebSocket server using the Server property.
2. Configure the **public and private keys** in the **WebPush.VAPID** property. (Registered users can download an executable that generates the VAPID keys for windows).
3. Requires deploying the **OpenSSL 3.0.0 version**
4. In the **WebPush.Endpoints** property you can define your own endpoints to handle the WebPush subscriptions; by default, accessing the "/sgcWebPush.html" endpoint will show a simple webpage that allows you to subscribe to the WebPush notifications.
5. Start the server and access the endpoint configured to test it.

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
procedure SendNotification(const aSubscription: TsgcHTTP_API_WebPush_PushSubscription; const aMessage: TsgcWebPushMessage);
procedure SendNotification(const aSubscription: TsgcHTTP_API_WebPush_PushSubscription; const aMessage: string);
procedure BroadcastNotification(const aMessage: TsgcWebPushMessage);
procedure BroadcastNotification(const aMessage: string);
procedure KeepAlive(const aConnection: TsgcWSConnection; const aMessage: string);
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall SendNotification(TsgcHTTP_API_WebPush_PushSubscription * const aSubscription, TsgcWebPushMessage * const aMessage);
void __fastcall SendNotification(TsgcHTTP_API_WebPush_PushSubscription * const aSubscription, const UnicodeString aMessage);
void __fastcall BroadcastNotification(TsgcWebPushMessage * const aMessage);
void __fastcall BroadcastNotification(const UnicodeString aMessage);
void __fastcall KeepAlive(TsgcWSConnection * const aConnection, const UnicodeString aMessage);
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `SendNotification` | Encrypts and POSTs a Web Push notification to a single subscription endpoint using the configured VAPID credentials. |
| `BroadcastNotification` | Sends the same notification to every subscription currently held in the internal Subscriptions list. |
| `KeepAlive` | Inherited helper that writes a keepalive/ping frame to a single WebSocket connection so idle links stay open through proxies. |

## Method details

### SendNotification

Encrypts and POSTs a Web Push notification to a single subscription endpoint using the configured VAPID credentials.

```pascal
procedure SendNotification(const aSubscription: TsgcHTTP_API_WebPush_PushSubscription; const aMessage: TsgcWebPushMessage);
procedure SendNotification(const aSubscription: TsgcHTTP_API_WebPush_PushSubscription; const aMessage: string);
```

```cpp
void __fastcall SendNotification(TsgcHTTP_API_WebPush_PushSubscription * const aSubscription, TsgcWebPushMessage * const aMessage);
void __fastcall SendNotification(TsgcHTTP_API_WebPush_PushSubscription * const aSubscription, const UnicodeString aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSubscription` | `const TsgcHTTP_API_WebPush_PushSubscription` | Target subscription carrying the push service Endpoint plus the browser's p256dh PublicKey and AuthSecret used to encrypt the payload. |
| `aMessage` | `const TsgcWebPushMessage` | Structured message with Title, Body, Icon and Url; serialized to JSON via `AsJSON` before encryption. |

**Remarks**

Preferred overload when you want the library to build a well-formed notification payload for the browser's service worker. The message's `AsJSON` representation is encrypted with aes128gcm using the subscription's keys and POSTed to the push service following RFC 8030.

Use this overload when you already hold a pre-built JSON or plain-text payload (for example produced by TsgcJSON or loaded from storage). Push services normally accept up to ~4 KB of encrypted content; exceeding that triggers a 413 response that is re-raised via `OnWebPushSendNotificationException`.

**Example**

```pascal
var
  oMessage: TsgcWebPushMessage;
begin
  oMessage := TsgcWebPushMessage.Create;
  try
    oMessage.Title := 'eSeGeCe Notification';
    oMessage.Body  := 'Subscription Successfully Registered!!!';
    oMessage.Icon  := 'https://www.esegece.com/images/esegece_logo_small.png';
    oMessage.Url   := 'https://www.esegece.com';
    sgcWSAPIServer_WebPush1.SendNotification(aSubscription, oMessage);
  finally
    oMessage.Free;
  end;
end;
```

```pascal
sgcWSAPIServer_WebPush1.SendNotification(aSubscription,
  '{"title":"Hello","body":"Raw JSON payload","data":{"url":"https://www.esegece.com"}}');
```

### BroadcastNotification

Sends the same notification to every subscription currently held in the internal Subscriptions list.

```pascal
procedure BroadcastNotification(const aMessage: TsgcWebPushMessage);
procedure BroadcastNotification(const aMessage: string);
```

```cpp
void __fastcall BroadcastNotification(TsgcWebPushMessage * const aMessage);
void __fastcall BroadcastNotification(const UnicodeString aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `const TsgcWebPushMessage` | Structured notification (Title/Body/Icon/Url) serialized once via `AsJSON` and reused for each subscription. |

**Remarks**

Iterates the thread-safe `Subscriptions` list under a lock and calls `SendNotification` for each entry. If a send fails, `OnWebPushSendNotificationException` fires and, when `Remove` is returned **True** (the default), the subscription is automatically dropped from the list — ideal for cleaning up 404/410 responses from the push service.

Convenience overload when the broadcast payload is already serialized. You can add or remove subscriptions manually through `Subscriptions.AddSubscription`/`Subscriptions.RemoveSubscription` if you manage persistence yourself.

**Example**

```pascal
var
  oMessage: TsgcWebPushMessage;
begin
  oMessage := TsgcWebPushMessage.Create;
  try
    oMessage.Title := 'eSeGeCe Notification';
    oMessage.Body  := 'New version released!!!';
    oMessage.Icon  := 'https://www.esegece.com/images/esegece_logo_small.png';
    oMessage.Url   := 'https://www.esegece.com';
    sgcWSAPIServer_WebPush1.BroadcastNotification(oMessage);
  finally
    oMessage.Free;
  end;
end;
```

```pascal
sgcWSAPIServer_WebPush1.BroadcastNotification(
  '{"title":"Heads up","body":"Server restarting in 5 min"}');
```

### KeepAlive

Inherited helper that writes a keepalive/ping frame to a single WebSocket connection so idle links stay open through proxies.

```pascal
procedure KeepAlive(const aConnection: TsgcWSConnection; const aMessage: string);
```

```cpp
void __fastcall KeepAlive(TsgcWSConnection * const aConnection, const UnicodeString aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `const TsgcWSConnection` | WebSocket connection held by the attached server that should receive the keepalive frame. |
| `aMessage` | `const string` | Optional payload carried inside the keepalive frame; pass an empty string for a bare ping. |

**Remarks**

Exposed by the base API server class for scenarios where the same component also manages long-lived WebSocket sessions alongside the Web Push HTTP endpoints. Typical Web Push traffic is short-lived HTTPS POSTs to the browser push service and does not require keepalives, so you normally only call this method when you have upgraded a client to WebSocket through the same listener.

**Example**

```pascal
sgcWSAPIServer_WebPush1.KeepAlive(aConnection, '');
```

