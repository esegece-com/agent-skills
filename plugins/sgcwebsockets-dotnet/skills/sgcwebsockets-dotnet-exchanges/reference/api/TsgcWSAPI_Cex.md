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
| `OnCexAuthenticated` | [TsgcWSCexAuthenticatedEvent](../types/TsgcWSCexAuthenticatedEvent.md) |
| `OnCexConnect` | [TsgcWSCexConnectEvent](../types/TsgcWSCexConnectEvent.md) |
| `OnCexDisconnect` | [TsgcWSCexDisconnectEvent](../types/TsgcWSCexDisconnectEvent.md) |
| `OnCexDisconnecting` | [TsgcWSCexDisconnectingEvent](../types/TsgcWSCexDisconnectingEvent.md) |
| `OnCexError` | [TsgcWSCexErrorEvent](../types/TsgcWSCexErrorEvent.md) |
| `OnCexMessage` | [TsgcWSCexMessageExEvent](../types/TsgcWSCexMessageExEvent.md) |
| `OnCexSubscribed` | [TsgcWSCexSubscribedEvent](../types/TsgcWSCexSubscribedEvent.md) |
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
| `int Authenticate()` | `int` |
| `int CancelOrderRequest(string OrderId)` | `int` |
| `int CancelReplaceOrder(string OrderId, string SymbolPair1, string SymbolPair2, double Amount, double Price, TsgcWSCexOrderType OrderType)` | `int` |
| `int ClosePosition(string PositionId, string SymbolPair1, string SymbolPair2)` | `int` |
| `int GetArchivedOrders(string SymbolPair1, string SymbolPair2, int Limit)` | `int` |
| `int GetBalance()` | `int` |
| `int GetOpenOrders(string SymbolPair1, string SymbolPair2)` | `int` |
| `int GetOpenPositions(string SymbolPair1, string SymbolPair2)` | `int` |
| `int GetOrderRequest(string OrderId)` | `int` |
| `int GetPosition(string PositionId)` | `int` |
| `int GetTicker(string SymbolPair1, string SymbolPair2)` | `int` |
| `int OpenPosition(string SymbolPair1, string SymbolPair2, string Symbol, int Amount, int Leverage, bool AnySlippage, double EOPrice, double StopLossPrice)` | `int` |
| `int Ping()` | `int` |
| `int PlaceOrder(string SymbolPair1, string SymbolPair2, double Amount, double Price, TsgcWSCexOrderType OrderType)` | `int` |
| `int SubscribeChart(TsgcWSCexPeriods Period, string SymbolPair1, string SymbolPair2)` | `int` |
| `int SubscribeOrderBook(string SymbolPair1, string SymbolPair2, bool Subscribe, int Depth)` | `int` |
| `int SubscribePair(string SymbolPair1, string SymbolPair2)` | `int` |
| `int SubscribeTickers()` | `int` |
| `int UnSubscribeOrderBook(string SymbolPair1, string SymbolPair2)` | `int` |
| `int UnSubscribePair(string SymbolPair1, string SymbolPair2)` | `int` |
| `int UnSubscribeTickers()` | `int` |

