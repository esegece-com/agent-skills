# TsgcWSAPI_Bitfinex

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
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnBitfinexAuthenticated` | [TsgcWSBitfinexAuthenticatedEvent](../types/TsgcWSBitfinexAuthenticatedEvent.md) |
| `OnBitfinexConnect` | [TsgcWSBitfinexConnectEvent](../types/TsgcWSBitfinexConnectEvent.md) |
| `OnBitfinexDisconnect` | [TsgcWSBitfinexDisconnectEvent](../types/TsgcWSBitfinexDisconnectEvent.md) |
| `OnBitfinexError` | [TsgcWSBitfinexErrorEvent](../types/TsgcWSBitfinexErrorEvent.md) |
| `OnBitfinexHTTPException` | [TsgcWSBitfinexHTTPExceptionEvent](../types/TsgcWSBitfinexHTTPExceptionEvent.md) |
| `OnBitfinexInfoMsg` | [TsgcWSBitfinexInfoMsgEvent](../types/TsgcWSBitfinexInfoMsgEvent.md) |
| `OnBitfinexMessage` | [TsgcWSBitfinexMessageEvent](../types/TsgcWSBitfinexMessageEvent.md) |
| `OnBitfinexSubscribed` | [TsgcWSBitfinexSubscribedEvent](../types/TsgcWSBitfinexSubscribedEvent.md) |
| `OnBitfinexUnSubscribed` | [TsgcWSBitfinexUnSubscribedEvent](../types/TsgcWSBitfinexUnSubscribedEvent.md) |
| `OnBitfinexUnauth` | [TsgcWSBitfinexUnauthEvent](../types/TsgcWSBitfinexUnauthEvent.md) |
| `OnBitfinexUpdate` | [TsgcWSBitfinexUpdateEvent](../types/TsgcWSBitfinexUpdateEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int Authenticate(string APIKey, string AuthPayload, string AuthNonce, string AuthSig)` | `int` |
| `int Configuration(int Flags)` | `int` |
| `int Ping()` | `int` |
| `int SubscribeCandles(string Key)` | `int` |
| `int SubscribeOrderBook(string Pair, TsgcWSBitfinexPrecision Precision, TsgcWSBitfinexFrequency Frequency, int Length)` | `int` |
| `int SubscribeRawOrderBook(string Pair)` | `int` |
| `int SubscribeTicker(string Symbol)` | `int` |
| `int SubscribeTrades(string Symbol)` | `int` |
| `int UnAuthenticate()` | `int` |
| `int UnSubscribeCandles(int ChanId)` | `int` |
| `int UnSubscribeOrderBook(int ChanId)` | `int` |
| `int UnSubscribeRawOrderBook(int ChanId)` | `int` |
| `int UnSubscribeTicker(int ChanId)` | `int` |
| `int UnSubscribeTrades(int ChanId)` | `int` |

