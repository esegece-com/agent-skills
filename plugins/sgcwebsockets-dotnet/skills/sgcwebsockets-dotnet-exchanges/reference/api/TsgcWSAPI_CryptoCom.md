# TsgcWSAPI_CryptoCom

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `TsgcWSCryptoCom_Options CryptoCom { get; set; }` | [TsgcWSCryptoCom_Options](../types/TsgcWSCryptoCom_Options.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTP_API_CryptoCom_Rest REST_API { get; set; }` | [TsgcHTTP_API_CryptoCom_Rest](../types/TsgcHTTP_API_CryptoCom_Rest.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnCryptoComAuthentication` | [TsgcWSCryptoComAuthenticationEvent](../types/TsgcWSCryptoComAuthenticationEvent.md) |
| `OnCryptoComData` | [TsgcWSCryptoComDataEvent](../types/TsgcWSCryptoComDataEvent.md) |
| `OnCryptoComError` | [TsgcWSCryptoComErrorEvent](../types/TsgcWSCryptoComErrorEvent.md) |
| `OnCryptoComSubscribe` | [TsgcWSCryptoComSubscribeEvent](../types/TsgcWSCryptoComSubscribeEvent.md) |
| `OnCryptoComUnSubscribe` | [TsgcWSCryptoComUnSubscribeEvent](../types/TsgcWSCryptoComUnSubscribeEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHTTPException` | [TsgcWSCryptoComHTTPExceptionEvent](../types/TsgcWSCryptoComHTTPExceptionEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int Initialize()` | `int` |
| `int Ping()` | `int` |
| `int SubscribeBalance()` | `int` |
| `int SubscribeBook(string InstrumentName, string Depth)` | `int` |
| `int SubscribeCandlestick(string InstrumentName, string Interval)` | `int` |
| `int SubscribeOrders(string InstrumentName)` | `int` |
| `int SubscribeTicker(string InstrumentName)` | `int` |
| `int SubscribeTrade(string InstrumentName)` | `int` |
| `int SubscribeUserTrades(string InstrumentName)` | `int` |
| `int UnSubscribeBalance()` | `int` |
| `int UnSubscribeBook(string InstrumentName, string Depth)` | `int` |
| `int UnSubscribeCandlestick(string InstrumentName, string Interval)` | `int` |
| `int UnSubscribeOrders(string InstrumentName)` | `int` |
| `int UnSubscribeTicker(string InstrumentName)` | `int` |
| `int UnSubscribeTrade(string InstrumentName)` | `int` |
| `int UnSubscribeUserTrades(string InstrumentName)` | `int` |

