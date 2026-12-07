# TsgcWSAPI_Cex

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCex_Options Cex { get; set; }` | [TsgcWSCex_Options](../types/TsgcWSCex_Options.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnCexAuthenticated` | [TsgcWSCexAuthenticatedEvent](../types/TsgcWSCexAuthenticatedEvent.md) |
| `OnCexConnect` | [TsgcWSCexConnectEvent](../types/TsgcWSCexConnectEvent.md) |
| `OnCexDisconnect` | [TsgcWSCexDisconnectEvent](../types/TsgcWSCexDisconnectEvent.md) |
| `OnCexDisconnecting` | [TsgcWSCexDisconnectingEvent](../types/TsgcWSCexDisconnectingEvent.md) |
| `OnCexError` | [TsgcWSCexErrorEvent](../types/TsgcWSCexErrorEvent.md) |
| `OnCexMessage` | [TsgcWSCexMessageEvent](../types/TsgcWSCexMessageEvent.md) |
| `OnCexSubscribed` | [TsgcWSCexSubscribedEvent](../types/TsgcWSCexSubscribedEvent.md) |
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
| `void Authenticate()` | `void` |
| `void CancelOrderRequest(string aOrderId)` | `void` |
| `void CancelReplaceOrder(string aOrderId, string aSymbolPair1, string aSymbolPair2, double aAmount, double aPrice, TsgcWSCexOrderType aType)` | `void` |
| `void ClosePosition(string aId, string aSymbolPair1, string aSymbolPair2)` | `void` |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void GetArchivedOrders(string aSymbolPair1, string aSymbolPair2, int aLimit)` | `void` |
| `void GetBalance()` | `void` |
| `void GetOpenOrders(string aSymbolPair1, string aSymbolPair2)` | `void` |
| `void GetOpenPositions(string aSymbolPair1, string aSymbolPair2)` | `void` |
| `void GetOrderRequest(string aOrderId)` | `void` |
| `void GetPosition(string aId)` | `void` |
| `void GetTicker(string aSymbolPair1, string aSymbolPair2)` | `void` |
| `void OpenPosition(string aSymbolPair1, string aSymbolPair2, string aSymbol, int aAmount, int aLeverage, bool aAnySlippage, double aEOPrice, double aStopLossPrice)` | `void` |
| `void Ping()` | `void` |
| `void PlaceOrder(string aSymbolPair1, string aSymbolPair2, double aAmount, double aPrice, TsgcWSCexOrderType aType)` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SubscribeChart(TsgcWSCexPeriods aPeriod, string aSymbolPair1, string aSymbolPair2)` | `void` |
| `void SubscribeOrderBook(string aSymbolPair1, string aSymbolPair2, bool aSubscribe, int aDepth)` | `void` |
| `void SubscribePair(string aSymbolPair1, string aSymbolPair2)` | `void` |
| `void SubscribeTickers()` | `void` |
| `void UnSubscribeOrderBook(string aSymbolPair1, string aSymbolPair2)` | `void` |
| `void UnSubscribePair(string aSymbolPair1, string aSymbolPair2)` | `void` |
| `void UnSubscribeTickers()` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

