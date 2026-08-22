# TsgcWSAPI_CexPlus

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCexPlus_Options CexPlus { get; set; }` | [TsgcWSCexPlus_Options](../types/TsgcWSCexPlus_Options.md) |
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
| `OnCexPlusAuthenticated` | [TsgcWSCexPlusAuthenticatedEvent](../types/TsgcWSCexPlusAuthenticatedEvent.md) |
| `OnCexPlusConnect` | [TsgcWSCexPlusConnectEvent](../types/TsgcWSCexPlusConnectEvent.md) |
| `OnCexPlusDisconnect` | [TsgcWSCexPlusDisconnectEvent](../types/TsgcWSCexPlusDisconnectEvent.md) |
| `OnCexPlusDisconnecting` | [TsgcWSCexPlusDisconnectingEvent](../types/TsgcWSCexPlusDisconnectingEvent.md) |
| `OnCexPlusError` | [TsgcWSCexPlusErrorEvent](../types/TsgcWSCexPlusErrorEvent.md) |
| `OnCexPlusMessage` | [TsgcWSCexPlusMessageExEvent](../types/TsgcWSCexPlusMessageExEvent.md) |
| `OnCexPlusSubscribed` | [TsgcWSCexPlusSubscribedEvent](../types/TsgcWSCexPlusSubscribedEvent.md) |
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
| `int CancelAllOrders()` | `int` |
| `int CancelOrder(string CancelRequestId, string OrderId, string ClientOrderId)` | `int` |
| `int CreateAccount(string AccountId, string Currency)` | `int` |
| `int GetAccountStatus()` | `int` |
| `int GetCandles(string Pair, TsgcWSCexPlusDataType DataType, TsgcWSCexPlusResolution Resolution, double FromDate, double ToDate, int Limit)` | `int` |
| `int GetCurrenciesInfo(string Currency)` | `int` |
| `int GetCurrentFee(string Pair)` | `int` |
| `int GetFeeStrategy()` | `int` |
| `int GetOrderBook(string Pair)` | `int` |
| `int GetOrders(string ClientOrderId, long OrderId, string Pair, string Side)` | `int` |
| `int GetPairsInfo(string Pair)` | `int` |
| `int GetProcessingInfo(string Currency)` | `int` |
| `int GetServerTime()` | `int` |
| `int GetTicker(string Pair)` | `int` |
| `int GetTradeHistory(string Pair, TsgcWSCexPlusSide Side, double FromDateISO, double ToDateISO, string FromTradeId, string ToTradeId, int PageSize)` | `int` |
| `int GetVolume()` | `int` |
| `int GetWalletBalance()` | `int` |
| `int Ping()` | `int` |
| `int SubscribeAccountEvents()` | `int` |
| `int SubscribeOrderBook(string Pair)` | `int` |
| `int SubscribeTrade(string Pair)` | `int` |
| `int UnSubscribeAccountEvents()` | `int` |
| `int UnSubscribeOrderBook(string Pair)` | `int` |
| `int UnSubscribeTrade(string Pair)` | `int` |

