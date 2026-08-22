# TsgcWSAPI_GateIO

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `TsgcWSGateIO_Options GateIO { get; set; }` | [TsgcWSGateIO_Options](../types/TsgcWSGateIO_Options.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnGateIOAuthentication` | [TsgcWSGateIOAuthenticationEvent](../types/TsgcWSGateIOAuthenticationEvent.md) |
| `OnGateIOData` | [TsgcWSGateIODataEvent](../types/TsgcWSGateIODataEvent.md) |
| `OnGateIOError` | [TsgcWSGateIOErrorEvent](../types/TsgcWSGateIOErrorEvent.md) |
| `OnGateIOSubscribe` | [TsgcWSGateIOSubscribeEvent](../types/TsgcWSGateIOSubscribeEvent.md) |
| `OnGateIOUnSubscribe` | [TsgcWSGateIOUnSubscribeEvent](../types/TsgcWSGateIOUnSubscribeEvent.md) |
| `OnHTTPException` | [TsgcWSGateIOHTTPExceptionEvent](../types/TsgcWSGateIOHTTPExceptionEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int Ping()` | `int` |
| `int SubscribeBalances()` | `int` |
| `int SubscribeOrderBook(string Symbol, string Level, string Interval)` | `int` |
| `int SubscribeOrders(string Symbol)` | `int` |
| `int SubscribeTicker(string Symbol)` | `int` |
| `int SubscribeTrades(string Symbol)` | `int` |
| `int UnSubscribeBalances()` | `int` |
| `int UnSubscribeOrderBook(string Symbol, string Level, string Interval)` | `int` |
| `int UnSubscribeOrders(string Symbol)` | `int` |
| `int UnSubscribeTicker(string Symbol)` | `int` |
| `int UnSubscribeTrades(string Symbol)` | `int` |

