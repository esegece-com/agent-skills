# TsgcWSAPI_CryptoCom

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCryptoComChannel Channel { get; set; }` | [TsgcWSCryptoComChannel](../types/TsgcWSCryptoComChannel.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `TsgcWSCryptoCom_Options CryptoCom { get; set; }` | [TsgcWSCryptoCom_Options](../types/TsgcWSCryptoCom_Options.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_CryptoCom REST_API { get; set; }` | [TsgcHTTP_API_CryptoCom](../types/TsgcHTTP_API_CryptoCom.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnCryptoComAuthentication` | [TsgcWSCryptoComAuthenticationEvent](../types/TsgcWSCryptoComAuthenticationEvent.md) |
| `OnCryptoComData` | [TsgcWSCryptoComDataEvent](../types/TsgcWSCryptoComDataEvent.md) |
| `OnCryptoComError` | [TsgcWSCryptoComErrorEvent](../types/TsgcWSCryptoComErrorEvent.md) |
| `OnCryptoComHTTPException` | [TsgcWSCryptoComHTTPExceptionEvent](../types/TsgcWSCryptoComHTTPExceptionEvent.md) |
| `OnCryptoComSubscribe` | [TsgcWSCryptoComSubscribeEvent](../types/TsgcWSCryptoComSubscribeEvent.md) |
| `OnCryptoComUnSubscribe` | [TsgcWSCryptoComUnSubscribeEvent](../types/TsgcWSCryptoComUnSubscribeEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void Initialize()` | `void` |
| `void Ping()` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `int SubscribeBalance()` | `int` |
| `int SubscribeBook(string aInstrumentName, string aDepth)` | `int` |
| `int SubscribeCandlestick(string aInstrumentName, string aInterval)` | `int` |
| `int SubscribeOrders(string aInstrumentName)` | `int` |
| `int SubscribeTicker(string aInstrumentName)` | `int` |
| `int SubscribeTrade(string aInstrumentName)` | `int` |
| `int SubscribeUserTrades(string aInstrumentName)` | `int` |
| `int UnSubscribeBalance()` | `int` |
| `int UnSubscribeBook(string aInstrumentName, string aDepth)` | `int` |
| `int UnSubscribeCandlestick(string aInstrumentName, string aInterval)` | `int` |
| `int UnSubscribeOrders(string aInstrumentName)` | `int` |
| `int UnSubscribeTicker(string aInstrumentName)` | `int` |
| `int UnSubscribeTrade(string aInstrumentName)` | `int` |
| `int UnSubscribeUserTrades(string aInstrumentName)` | `int` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

