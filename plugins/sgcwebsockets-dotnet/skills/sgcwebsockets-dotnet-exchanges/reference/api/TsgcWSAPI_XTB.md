# TsgcWSAPI_XTB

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
| `TsgcWSXTB_Options XTB { get; set; }` | [TsgcWSXTB_Options](../types/TsgcWSXTB_Options.md) |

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
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnXTBConnect` | [TsgcWSXTBConnectEvent](../types/TsgcWSXTBConnectEvent.md) |
| `OnXTBError` | [TsgcWSXTBErrorEvent](../types/TsgcWSXTBErrorEvent.md) |
| `OnXTBMessage` | [TsgcWSXTBMessageEvent](../types/TsgcWSXTBMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int GetAllSymbols()` | `int` |
| `int GetCalendar()` | `int` |
| `int GetChartLastRequest(string Symbol, TsgcWSXTBPeriod Period, double Start)` | `int` |
| `int GetChartRangeRequest(string Symbol, TsgcWSXTBPeriod Period, double Start, double End, int Ticks)` | `int` |
| `int GetCommissionDef(string Symbol, double Volume)` | `int` |
| `int GetCurrentUserData()` | `int` |
| `int GetIbsHistory(double Start, double End)` | `int` |
| `int GetMarginLevel()` | `int` |
| `int GetMarginTrade(string Symbol, double Volume)` | `int` |
| `int GetNews(double Start, double End)` | `int` |
| `int GetProfitCalculation(double ClosePrice, TsgcWSXTBCmd Cmd, double OpenPrice, string Symbol, double Volume)` | `int` |
| `int GetServerTime()` | `int` |
| `int GetStepRules()` | `int` |
| `int GetSymbol(string Symbol)` | `int` |
| `int GetTickPrices(string Symbol, int Level, double Timestamp)` | `int` |
| `int GetTradeRecords(long Order)` | `int` |
| `int GetTrades(bool OpenedOnly)` | `int` |
| `int GetTradesHistory(double Start, double End)` | `int` |
| `int GetTradingHours(string Symbol)` | `int` |
| `int GetVersion()` | `int` |
| `int Login()` | `int` |
| `int Logout()` | `int` |
| `int Ping()` | `int` |
| `int SubscribeBalance()` | `int` |
| `int SubscribeCandles(string Symbol)` | `int` |
| `int SubscribeKeepAlive()` | `int` |
| `int SubscribeNews()` | `int` |
| `int SubscribePing()` | `int` |
| `int SubscribeProfits()` | `int` |
| `int SubscribeTickPrices(string Symbol, int MinArrivalTime, int MaxLevel)` | `int` |
| `int SubscribeTradeStatus()` | `int` |
| `int SubscribeTrades()` | `int` |
| `int TradeTransaction(TsgcWSXTBCmd Cmd, string CustomContent, double Expiration, int Offset, long Order, double Price, double StopLoss, string Symbol, double TakeProfit, TsgcWSXTBType Type, double Volume)` | `int` |
| `int TradeTransactionStatus(long Order)` | `int` |
| `int UnSubscribeBalance()` | `int` |
| `int UnSubscribeCandles(string Symbol)` | `int` |
| `int UnSubscribeKeepAlive()` | `int` |
| `int UnSubscribeNews()` | `int` |
| `int UnSubscribeProfits()` | `int` |
| `int UnSubscribeTickPrices(string Symbol)` | `int` |
| `int UnSubscribeTradeStatus()` | `int` |
| `int UnSubscribeTrades()` | `int` |
| `int UnsubscribeCandles(string Symbol)` | `int` |

