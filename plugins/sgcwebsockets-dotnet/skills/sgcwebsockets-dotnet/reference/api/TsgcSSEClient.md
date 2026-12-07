# TsgcSSEClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP_SSE_Client

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcSSEClient is a Server-Sent Events (EventSource) client that receives a text/event-stream over HTTP and reconnects automatically.

TsgcSSEClient connects to a URL that returns a `text/event-stream`, reads the stream on a background thread and fires an event for every message the server pushes. When the stream ends or the network fails, the client reconnects automatically and sends the `Last-Event-ID` header, so the server can resume the stream from the last event received. A `retry:` field sent by the server sets the reconnection delay for the rest of the session. The component is available in all editions and is registered in the **SGC HTTP** palette tab.

Follow the steps below to configure this component:

**1.** Create a new instance of **TsgcSSEClient** component and set the **URL** of the event stream.

**2.** Handle the **OnEvent** event and call **Open**. Example:

How the client reacts to the server response:

- **200 with text/event-stream**: the stream opens, OnOpen fires and every event fires OnEvent.
- **3xx redirect**: the redirect is followed.
- **204 No Content**: the server asks the client to stop. The client closes without an error and does not reconnect.
- **Any other status, or a wrong content type**: OnError fires, then OnClose, and the client does not reconnect.
- **Network error or read timeout**: OnError fires and the client reconnects using ReconnectOptions.
- **End of the stream**: the client reconnects using ReconnectOptions.

ReconnectOptions.MaxAttempts counts consecutive failures, and the counter restarts every time a connection opens. Use **Headers** to add request headers such as a bearer token, and **OnBeforeConnect** to configure TLS, a proxy or authentication on the underlying TsgcHTTP1Client.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `List<string> Headers { get; }` | `List<string>` | Extra HTTP request headers sent with every connection attempt, one Name: Value pair per line. |
| `string LastEventId { get; set; }` | `string` | Id of the last event received, sent as Last-Event-ID when the client reconnects. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | Controls how the events are dispatched to the main thread. |
| `TsgcSSEReadyState ReadyState { get; }` | [TsgcSSEReadyState](../types/TsgcSSEReadyState.md) | Current state of the connection: connecting, open or closed. |
| `TsgcSSEClient_ReconnectOptions ReconnectOptions { get; set; }` | [TsgcSSEClient_ReconnectOptions](../types/TsgcSSEClient_ReconnectOptions.md) | Controls the automatic reconnection after the stream ends or a network error happens. |
| `string URL { get; set; }` | `string` | Address of the event stream the client connects to. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBeforeConnect` | [TsgcSSEBeforeConnectEvent](../types/TsgcSSEBeforeConnectEvent.md) | Fires before every connection attempt with the HTTP client, to configure TLS, proxy and authentication. |
| `OnClose` | [TsgcSSENotifyEvent](../types/TsgcSSENotifyEvent.md) | Fires when the client stops for good. |
| `OnError` | [TsgcSSEErrorEvent](../types/TsgcSSEErrorEvent.md) | Fires when a connection attempt or the stream fails. |
| `OnEvent` | [TsgcSSEEventEvent](../types/TsgcSSEEventEvent.md) | Fires for every event received from the server. |
| `OnOpen` | [TsgcSSENotifyEvent](../types/TsgcSSENotifyEvent.md) | Fires when the server accepts the stream. |
| `OnReconnect` | [TsgcSSEReconnectEvent](../types/TsgcSSEReconnectEvent.md) | Fires before every reconnection attempt so the delay can be changed or the reconnection cancelled. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Close()` | `void` | Stops the stream and the automatic reconnection. |
| `void Dispose()` | `void` | |
| `void Open()` | `void` | Starts connecting to URL on a background thread. |

## Method details

### Close

Stops the stream and the automatic reconnection.

```csharp
void Close();
```

**Remarks**

Stops the background thread, cancels any pending reconnection and sets `ReadyState` to `sseClosed`. `LastEventId` keeps its value after `Close`, so it can be saved and restored later.

### Open

Starts connecting to URL on a background thread.

```csharp
void Open();
```

**Remarks**

Returns immediately. The connection runs on a background thread: OnBeforeConnect fires for every attempt, OnOpen fires when the server accepts the stream and OnEvent fires for every event. If `LastEventId` has a value, it is sent in the `Last-Event-ID` header of the first request too.

