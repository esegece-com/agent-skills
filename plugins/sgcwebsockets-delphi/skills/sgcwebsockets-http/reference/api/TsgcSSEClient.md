# TsgcSSEClient

unit: sgcHTTP_SSE_Client
Edition: Standard

Add `sgcHTTP_SSE_Client` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `ReadyState: TsgcSSEReadyState (read-only)` | [TsgcSSEReadyState](../types/TsgcSSEReadyState.md) | `__property TsgcSSEReadyState ReadyState /* read-only */;` | Current state of the connection: connecting, open or closed. |
| `LastEventId: string` | `string` | `__property UnicodeString LastEventId;` | Id of the last event received, sent as Last-Event-ID when the client reconnects. |
| `URL: string` | `string` | `__property UnicodeString URL;` | Address of the event stream the client connects to. |
| `Headers: TStringList` | `TStringList` | `__property TStringList * Headers;` | Extra HTTP request headers sent with every connection attempt, one Name: Value pair per line. |
| `ReconnectOptions: TsgcSSEClient_ReconnectOptions` | [TsgcSSEClient_ReconnectOptions](../types/TsgcSSEClient_ReconnectOptions.md) | `__property TsgcSSEClient_ReconnectOptions * ReconnectOptions;` | Controls the automatic reconnection after the stream ends or a network error happens. |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Controls how the events are dispatched to the main thread. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnOpen: TsgcSSENotifyEvent` | [TsgcSSENotifyEvent](../types/TsgcSSENotifyEvent.md) | `__property TsgcSSENotifyEvent OnOpen;` | Fires when the server accepts the stream. |
| `OnEvent: TsgcSSEEventEvent` | [TsgcSSEEventEvent](../types/TsgcSSEEventEvent.md) | `__property TsgcSSEEventEvent OnEvent;` | Fires for every event received from the server. |
| `OnError: TsgcSSEErrorEvent` | [TsgcSSEErrorEvent](../types/TsgcSSEErrorEvent.md) | `__property TsgcSSEErrorEvent OnError;` | Fires when a connection attempt or the stream fails. |
| `OnReconnect: TsgcSSEReconnectEvent` | [TsgcSSEReconnectEvent](../types/TsgcSSEReconnectEvent.md) | `__property TsgcSSEReconnectEvent OnReconnect;` | Fires before every reconnection attempt so the delay can be changed or the reconnection cancelled. |
| `OnClose: TsgcSSENotifyEvent` | [TsgcSSENotifyEvent](../types/TsgcSSENotifyEvent.md) | `__property TsgcSSENotifyEvent OnClose;` | Fires when the client stops for good. |
| `OnBeforeConnect: TsgcSSEBeforeConnectEvent` | [TsgcSSEBeforeConnectEvent](../types/TsgcSSEBeforeConnectEvent.md) | `__property TsgcSSEBeforeConnectEvent OnBeforeConnect;` | Fires before every connection attempt with the HTTP client, to configure TLS, proxy and authentication. |

## Methods

Delphi

```pascal
procedure Open;
procedure Close;
```

C++Builder

```cpp
void __fastcall Open();
void __fastcall Close();
```

| Methods | Description |
| --- | --- |
| `Open` | Starts connecting to URL on a background thread. |
| `Close` | Stops the stream and the automatic reconnection. |

