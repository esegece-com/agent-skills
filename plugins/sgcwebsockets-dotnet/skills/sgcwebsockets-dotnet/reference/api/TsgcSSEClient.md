# TsgcSSEClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP_SSE_Client

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `List<string> Headers { get; }` | `List<string>` |
| `string LastEventId { get; set; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcSSEReadyState ReadyState { get; }` | [TsgcSSEReadyState](../types/TsgcSSEReadyState.md) |
| `TsgcSSEClient_ReconnectOptions ReconnectOptions { get; set; }` | [TsgcSSEClient_ReconnectOptions](../types/TsgcSSEClient_ReconnectOptions.md) |
| `string URL { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeConnect` | [TsgcSSEBeforeConnectEvent](../types/TsgcSSEBeforeConnectEvent.md) |
| `OnClose` | [TsgcSSENotifyEvent](../types/TsgcSSENotifyEvent.md) |
| `OnError` | [TsgcSSEErrorEvent](../types/TsgcSSEErrorEvent.md) |
| `OnEvent` | [TsgcSSEEventEvent](../types/TsgcSSEEventEvent.md) |
| `OnOpen` | [TsgcSSENotifyEvent](../types/TsgcSSENotifyEvent.md) |
| `OnReconnect` | [TsgcSSEReconnectEvent](../types/TsgcSSEReconnectEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Close()` | `void` |
| `void Dispose()` | `void` |
| `void Open()` | `void` |

