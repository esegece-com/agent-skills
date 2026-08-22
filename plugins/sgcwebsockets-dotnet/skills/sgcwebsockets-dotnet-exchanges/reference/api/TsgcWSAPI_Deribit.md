# TsgcWSAPI_Deribit

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `TsgcWSDeribit_Options Deribit { get; set; }` | [TsgcWSDeribit_Options](../types/TsgcWSDeribit_Options.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTP_API_Deribit_Rest REST_API { get; set; }` | [TsgcHTTP_API_Deribit_Rest](../types/TsgcHTTP_API_Deribit_Rest.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDeribitAuthentication` | [TsgcWSDeribitAuthenticationEvent](../types/TsgcWSDeribitAuthenticationEvent.md) |
| `OnDeribitData` | [TsgcWSDeribitDataEvent](../types/TsgcWSDeribitDataEvent.md) |
| `OnDeribitError` | [TsgcWSDeribitErrorEvent](../types/TsgcWSDeribitErrorEvent.md) |
| `OnDeribitSubscribe` | [TsgcWSDeribitSubscribeEvent](../types/TsgcWSDeribitSubscribeEvent.md) |
| `OnDeribitUnSubscribe` | [TsgcWSDeribitUnSubscribeEvent](../types/TsgcWSDeribitUnSubscribeEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHTTPException` | [TsgcWSDeribitHTTPExceptionEvent](../types/TsgcWSDeribitHTTPExceptionEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int Initialize()` | `int` |
| `int Ping()` | `int` |
| `int SubscribeAccountChanges(string Currency)` | `int` |
| `int SubscribeBookChange(string Instrument, string Interval)` | `int` |
| `int SubscribeCandle(string Instrument, string Resolution)` | `int` |
| `int SubscribeOrderBook(string Instrument, string Group, int Depth, string Interval)` | `int` |
| `int SubscribeOrders(string Instrument)` | `int` |
| `int SubscribePerpetual(string Instrument, string Interval)` | `int` |
| `int SubscribePositions(string Currency, string Kind)` | `int` |
| `int SubscribeTicker(string Instrument)` | `int` |
| `int SubscribeTrades(string Instrument)` | `int` |
| `int SubscribeUserTrades(string Instrument)` | `int` |
| `int UnSubscribeAccountChanges(string Currency)` | `int` |
| `int UnSubscribeBookChange(string Instrument, string Interval)` | `int` |
| `int UnSubscribeCandle(string Instrument, string Resolution)` | `int` |
| `int UnSubscribeOrderBook(string Instrument, string Group, int Depth, string Interval)` | `int` |
| `int UnSubscribeOrders(string Instrument)` | `int` |
| `int UnSubscribePerpetual(string Instrument, string Interval)` | `int` |
| `int UnSubscribePositions(string Currency, string Kind)` | `int` |
| `int UnSubscribeTicker(string Instrument)` | `int` |
| `int UnSubscribeTrades(string Instrument)` | `int` |
| `int UnSubscribeUserTrades(string Instrument)` | `int` |

