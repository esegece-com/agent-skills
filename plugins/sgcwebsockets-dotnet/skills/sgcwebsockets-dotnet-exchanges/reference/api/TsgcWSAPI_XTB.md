# TsgcWSAPI_XTB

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
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |
| `TsgcWSXTB_Options XTB { get; set; }` | [TsgcWSXTB_Options](../types/TsgcWSXTB_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnXTBConnect` | [TsgcWSXTBConnectEvent](../types/TsgcWSXTBConnectEvent.md) |
| `OnXTBError` | [TsgcWSXTBErrorEvent](../types/TsgcWSXTBErrorEvent.md) |
| `OnXTBMessage` | [TsgcWSXTBMessageEvent](../types/TsgcWSXTBMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void GetAllSymbols()` | `void` |
| `void GetCalendar()` | `void` |
| `void GetChartLastRequest(string aSymbol, TsgcWSXTBPeriod aPeriod, DateTime aStart)` | `void` |
| `void GetChartRangeRequest(string aSymbol, TsgcWSXTBPeriod aPeriod, DateTime aStart, DateTime aEnd, int aTicks)` | `void` |
| `void GetCommissionDef(string aSymbol, double aVolume)` | `void` |
| `void GetCurrentUserData()` | `void` |
| `void GetIbsHistory(DateTime aStart, DateTime aEnd)` | `void` |
| `void GetMarginLevel()` | `void` |
| `void GetMarginTrade(string aSymbol, double aVolume)` | `void` |
| `void GetNews(DateTime aStart, DateTime aEnd)` | `void` |
| `void GetProfitCalculation(double aClosePrice, TsgcWSXTBCmd aCmd, double aOpenPrice, string aSymbol, double aVolume)` | `void` |
| `void GetServerTime()` | `void` |
| `void GetStepRules()` | `void` |
| `void GetSymbol(string aSymbol)` | `void` |
| `void GetTickPrices(string aSymbol, int aLevel, DateTime aTimestamp)` | `void` |
| `void GetTradeRecords(long aOrder)` | `void` |
| `void GetTrades(bool aOpenedOnly)` | `void` |
| `void GetTradesHistory(DateTime aStart, DateTime aEnd)` | `void` |
| `void GetTradingHours(string aSymbol)` | `void` |
| `void GetVersion()` | `void` |
| `void Login()` | `void` |
| `void Logout()` | `void` |
| `void Ping()` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SubscribeBalance()` | `void` |
| `void SubscribeCandles(string aSymbol)` | `void` |
| `void SubscribeKeepAlive()` | `void` |
| `void SubscribeNews()` | `void` |
| `void SubscribePing()` | `void` |
| `void SubscribeProfits()` | `void` |
| `void SubscribeTickPrices(string aSymbol, int aMinArrivalTime, int aMaxLevel)` | `void` |
| `void SubscribeTradeStatus()` | `void` |
| `void SubscribeTrades()` | `void` |
| `void TradeTransaction(TsgcWSXTBCmd aCmd, string aCustomContent, DateTime aExpiration, int aOffset, long aOrder, double aPrice, double aStopLoss, string aSymbol, double aTakeProfit, TsgcWSXTBType aType, double aVolume)` | `void` |
| `void TradeTransactionStatus(long aOrder)` | `void` |
| `void UnSubscribeBalance()` | `void` |
| `void UnSubscribeCandles(string aSymbol)` | `void` |
| `void UnSubscribeKeepAlive()` | `void` |
| `void UnSubscribeNews()` | `void` |
| `void UnSubscribeProfits()` | `void` |
| `void UnSubscribeTickPrices(string aSymbol)` | `void` |
| `void UnSubscribeTradeStatus()` | `void` |
| `void UnSubscribeTrades()` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

