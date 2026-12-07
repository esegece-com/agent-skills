# TsgcWSAPIServer_WebPush

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Server_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

| Property | Type | Description |
| --- | --- | --- |
| `string LastError { get; }` | `string` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | WebSocket/HTTP server this API component is attached to; its HTTP listener is used to serve the Web Push endpoints (subscription, service worker, VAPID public key). |
| `TsgcWebPushSubscriptions Subscriptions { get; set; }` | [TsgcWebPushSubscriptions](../types/TsgcWebPushSubscriptions.md) | |
| `TsgcWSWebPush_Options WebPush { get; set; }` | [TsgcWSWebPush_Options](../types/TsgcWSWebPush_Options.md) | Options container for Web Push configuration: VAPID keys, client TLS/log settings and the built-in HTTP endpoints served by the component. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnWebPushSendNotificationException` | [TsgcWSWebPushSendNotificationException](../types/TsgcWSWebPushSendNotificationException.md) | Fires when an exception is raised while POSTing a notification to the push service (typical causes: 400 Bad Request, 404/410 Gone for expired endpoints, TLS or network failures). |
| `OnWebPushSubscription` | [TsgcWSWebPushSubscription](../types/TsgcWSWebPushSubscription.md) | Fires when a browser POSTs to the Subscription endpoint after calling PushManager.subscribe(); receive the endpoint, p256dh key and auth secret to persist server-side. |
| `OnWebPushUnsubscription` | [TsgcWSWebPushUnsubscription](../types/TsgcWSWebPushUnsubscription.md) | Fires when a browser POSTs to the Unsubscription endpoint (PushManager.unsubscribe() or service-worker change); use it to remove the subscription from your persistent store. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void BroadcastNotification(TsgcWebPushMessage aMessage)` | `void` | Sends the same notification to every subscription currently held in the internal Subscriptions list. |
| `void BroadcastNotification(string aMessage)` | `void` | Sends the same notification to every subscription currently held in the internal Subscriptions list. |
| `void Dispose()` | `void` | |
| `bool DoHTTPRequestAPI(TsgcHTTPRequest aRequest, TsgcHTTPResponse aResponse)` | `bool` | |
| `void QueueClear()` | `void` | |
| `void SendNotification(TsgcHTTP_API_WebPush_PushSubscription aSubscription, TsgcWebPushMessage aMessage)` | `void` | Encrypts and POSTs a Web Push notification to a single subscription endpoint using the configured VAPID credentials. |
| `void SendNotification(TsgcHTTP_API_WebPush_PushSubscription aSubscription, string aMessage)` | `void` | Encrypts and POSTs a Web Push notification to a single subscription endpoint using the configured VAPID credentials. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |

## Method details

### BroadcastNotification

Sends the same notification to every subscription currently held in the internal Subscriptions list.

```csharp
void BroadcastNotification(TsgcWebPushMessage aMessage);
void BroadcastNotification(string aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `TsgcWebPushMessage` | Structured notification (Title/Body/Icon/Url) serialized once via `AsJSON` and reused for each subscription. |

**Remarks**

Iterates the thread-safe `Subscriptions` list under a lock and calls `SendNotification` for each entry. If a send fails, `OnWebPushSendNotificationException` fires and, when `Remove` is returned **True** (the default), the subscription is automatically dropped from the list — ideal for cleaning up 404/410 responses from the push service.

Convenience overload when the broadcast payload is already serialized. You can add or remove subscriptions manually through `Subscriptions.AddSubscription`/`Subscriptions.RemoveSubscription` if you manage persistence yourself.

### SendNotification

Encrypts and POSTs a Web Push notification to a single subscription endpoint using the configured VAPID credentials.

```csharp
void SendNotification(TsgcHTTP_API_WebPush_PushSubscription aSubscription, TsgcWebPushMessage aMessage);
void SendNotification(TsgcHTTP_API_WebPush_PushSubscription aSubscription, string aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSubscription` | `TsgcHTTP_API_WebPush_PushSubscription` | Target subscription carrying the push service Endpoint plus the browser's p256dh PublicKey and AuthSecret used to encrypt the payload. |
| `aMessage` | `TsgcWebPushMessage` | Structured message with Title, Body, Icon and Url; serialized to JSON via `AsJSON` before encryption. |

**Remarks**

Preferred overload when you want the library to build a well-formed notification payload for the browser's service worker. The message's `AsJSON` representation is encrypted with aes128gcm using the subscription's keys and POSTed to the push service following RFC 8030.

Use this overload when you already hold a pre-built JSON or plain-text payload (for example produced by TsgcJSON or loaded from storage). Push services normally accept up to ~4 KB of encrypted content; exceeding that triggers a 413 response that is re-raised via `OnWebPushSendNotificationException`.

