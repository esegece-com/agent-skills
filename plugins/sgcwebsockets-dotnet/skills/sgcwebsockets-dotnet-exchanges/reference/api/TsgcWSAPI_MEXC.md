# TsgcWSAPI_MEXC

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string ID { get; set; }` | `string` |
| `TsgcWSMEXC_API_Options MEXCAPI { get; set; }` | [TsgcWSMEXC_API_Options](../types/TsgcWSMEXC_API_Options.md) |
| `TsgcWSMEXC_UserDataStreams_Options MEXCUserDataStreams { get; set; }` | [TsgcWSMEXC_UserDataStreams_Options](../types/TsgcWSMEXC_UserDataStreams_Options.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTP_API_MEXC_Rest REST_API { get; set; }` | [TsgcHTTP_API_MEXC_Rest](../types/TsgcHTTP_API_MEXC_Rest.md) |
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
| `OnHTTPException` | [TsgcWSMEXCHTTPExceptionEvent](../types/TsgcWSMEXCHTTPExceptionEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMEXCException` | [TsgcWSMEXCExceptionEvent](../types/TsgcWSMEXCExceptionEvent.md) |
| `OnMEXCMarketStream` | [TsgcWSMEXCMarketStreamEvent](../types/TsgcWSMEXCMarketStreamEvent.md) |
| `OnMEXCResponse` | [TsgcWSMEXCResponseEvent](../types/TsgcWSMEXCResponseEvent.md) |
| `OnMEXCUserDataStream` | [TsgcWSMEXCUserDataStreamEvent](../types/TsgcWSMEXCUserDataStreamEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int Ping()` | `int` |
| `int SubscribeAccountDeals()` | `int` |
| `int SubscribeAccountOrders()` | `int` |
| `int SubscribeAccountUpdate()` | `int` |
| `int SubscribeBookDepth(string Symbol, int Interval)` | `int` |
| `int SubscribeBookTicker(string Symbol, int Interval)` | `int` |
| `int SubscribeBookTickerBatch(string Symbol)` | `int` |
| `int SubscribeDiffDepth(string Symbol, int Interval)` | `int` |
| `int SubscribeKLine(string Symbol, TsgcWSMEXCKlineInterval Interval)` | `int` |
| `int SubscribeKline(string Symbol, TsgcWSMEXCKlineInterval Interval)` | `int` |
| `int SubscribeMiniTicker(string Symbol, string UTC)` | `int` |
| `int SubscribeMiniTickers(string UTC)` | `int` |
| `int SubscribeTrade(string Symbol, int Interval)` | `int` |
| `int UnSubscribeAccountDeals()` | `int` |
| `int UnSubscribeAccountOrders()` | `int` |
| `int UnSubscribeAccountUpdate()` | `int` |
| `int UnSubscribeBookDepth(string Symbol, int Interval)` | `int` |
| `int UnSubscribeBookTicker(string Symbol, int Interval)` | `int` |
| `int UnSubscribeBookTickerBatch(string Symbol)` | `int` |
| `int UnSubscribeDiffDepth(string Symbol, int Interval)` | `int` |
| `int UnSubscribeKLine(string Symbol, TsgcWSMEXCKlineInterval Interval)` | `int` |
| `int UnSubscribeKline(string Symbol, TsgcWSMEXCKlineInterval Interval)` | `int` |
| `int UnSubscribeMiniTicker(string Symbol, string UTC)` | `int` |
| `int UnSubscribeMiniTickers(string UTC)` | `int` |
| `int UnSubscribeTrade(string Symbol, int Interval)` | `int` |

