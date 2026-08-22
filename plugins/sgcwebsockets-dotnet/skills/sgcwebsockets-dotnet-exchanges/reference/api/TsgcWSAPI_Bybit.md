# TsgcWSAPI_Bybit

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSBybit_Options Bybit { get; set; }` | [TsgcWSBybit_Options](../types/TsgcWSBybit_Options.md) |
| `TsgcBybitClient BybitClient { get; set; }` | [TsgcBybitClient](../types/TsgcBybitClient.md) |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTP_API_Bybit_Rest REST_API { get; set; }` | [TsgcHTTP_API_Bybit_Rest](../types/TsgcHTTP_API_Bybit_Rest.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnBybitAuthentication` | [TsgcWSBybitAuthenticationEvent](../types/TsgcWSBybitAuthenticationEvent.md) |
| `OnBybitData` | [TsgcWSBybitDataEvent](../types/TsgcWSBybitDataEvent.md) |
| `OnBybitError` | [TsgcWSBybitErrorEvent](../types/TsgcWSBybitErrorEvent.md) |
| `OnBybitSubscribe` | [TsgcWSBybitSubscribeEvent](../types/TsgcWSBybitSubscribeEvent.md) |
| `OnBybitUnSubscribe` | [TsgcWSBybitUnSubscribeEvent](../types/TsgcWSBybitUnSubscribeEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHTTPException` | [TsgcWSBybitHTTPExceptionEvent](../types/TsgcWSBybitHTTPExceptionEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int Initialize()` | `int` |
| `int Ping()` | `int` |
| `int SubscribeExecution()` | `int` |
| `int SubscribeInsurance()` | `int` |
| `int SubscribeKLine(string Symbol, TsgcBybitKLineInterval Interval)` | `int` |
| `int SubscribeLT_KLine(string Symbol, TsgcBybitKLineInterval Interval)` | `int` |
| `int SubscribeLT_Nav(string Symbol)` | `int` |
| `int SubscribeLT_Ticker(string Symbol)` | `int` |
| `int SubscribeLiquidation(string Symbol)` | `int` |
| `int SubscribeOrder()` | `int` |
| `int SubscribeOrderBook(string Symbol, int Level)` | `int` |
| `int SubscribePosition()` | `int` |
| `int SubscribeTicker(string Symbol)` | `int` |
| `int SubscribeTrade(string Symbol)` | `int` |
| `int SubscribeWallet()` | `int` |
| `int UnSubscribeExecution()` | `int` |
| `int UnSubscribeInsurance()` | `int` |
| `int UnSubscribeKLine(string Symbol, TsgcBybitKLineInterval Interval)` | `int` |
| `int UnSubscribeLT_KLine(string Symbol, TsgcBybitKLineInterval Interval)` | `int` |
| `int UnSubscribeLT_Nav(string Symbol)` | `int` |
| `int UnSubscribeLT_Ticker(string Symbol)` | `int` |
| `int UnSubscribeLiquidation(string Symbol)` | `int` |
| `int UnSubscribeOrder()` | `int` |
| `int UnSubscribeOrderBook(string Symbol, int Level)` | `int` |
| `int UnSubscribePosition()` | `int` |
| `int UnSubscribeTicker(string Symbol)` | `int` |
| `int UnSubscribeTrade(string Symbol)` | `int` |
| `int UnSubscribeWallet()` | `int` |

