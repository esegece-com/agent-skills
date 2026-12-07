# TsgcWSAPI_Bitfinex

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `bool RawMessages { get; set; }` | `bool` |
| `bool Resubscribe { get; set; }` | `bool` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnBitfinexAuth` | [TsgcWSBitfinexAuthEvent](../types/TsgcWSBitfinexAuthEvent.md) |
| `OnBitfinexConnect` | [TsgcWSBitfinexConnectEvent](../types/TsgcWSBitfinexConnectEvent.md) |
| `OnBitfinexError` | [TsgcWSBitfinexErrorEvent](../types/TsgcWSBitfinexErrorEvent.md) |
| `OnBitfinexInfoMsg` | [TsgcWSBifinexInfoMessageEvent](../types/TsgcWSBifinexInfoMessageEvent.md) |
| `OnBitfinexSubscribed` | [TsgcWSBitfinexSubscribedEvent](../types/TsgcWSBitfinexSubscribedEvent.md) |
| `OnBitfinexUnSubscribed` | [TsgcWSBitfinexUnSubscribedEvent](../types/TsgcWSBitfinexUnSubscribedEvent.md) |
| `OnBitfinexUnauth` | [TsgcWSBitfinexUnauthEvent](../types/TsgcWSBitfinexUnauthEvent.md) |
| `OnBitfinexUpdate` | [TsgcWSBitfinexUpdate](../types/TsgcWSBitfinexUpdate.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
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
| `void Authenticate(string aAPIKey, string aAuthPayload, string aAuthNonce, string aAuthSig, string aAPISecret)` | `void` |
| `void Configuration(int aFlags)` | `void` |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void Ping()` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SubscribeCandles(string aKey)` | `void` |
| `void SubscribeOrderBook(string aPair, TsgcWSBitfinexPrecision aPrecision, TsgcWSBitfinexFrequency aFrequency, int aLength)` | `void` |
| `void SubscribeRawOrderBook(string aPair)` | `void` |
| `void SubscribeTicker(string aSymbol)` | `void` |
| `void SubscribeTrades(string aSymbol)` | `void` |
| `void UnAuthenticate()` | `void` |
| `void UnSubscribeCandles(int aChanId)` | `void` |
| `void UnSubscribeOrderBook(int aChanId)` | `void` |
| `void UnSubscribeRawOrderBook(int aChanId)` | `void` |
| `void UnSubscribeTicker(int aChanId)` | `void` |
| `void UnSubscribeTrades(int aChanId)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

