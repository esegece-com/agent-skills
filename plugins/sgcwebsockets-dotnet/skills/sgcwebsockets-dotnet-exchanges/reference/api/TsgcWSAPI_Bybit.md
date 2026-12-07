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
| `TsgcWSBybitClient BybitClient { get; set; }` | [TsgcWSBybitClient](../types/TsgcWSBybitClient.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_Bybit REST_API { get; set; }` | [TsgcHTTP_API_Bybit](../types/TsgcHTTP_API_Bybit.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnBybitAuthentication` | [TsgcWSBybitAuthenticationEvent](../types/TsgcWSBybitAuthenticationEvent.md) |
| `OnBybitData` | [TsgcWSBybitDataEvent](../types/TsgcWSBybitDataEvent.md) |
| `OnBybitError` | [TsgcWSBybitErrorEvent](../types/TsgcWSBybitErrorEvent.md) |
| `OnBybitHTTPException` | [TsgcWSBybitHTTPExceptionEvent](../types/TsgcWSBybitHTTPExceptionEvent.md) |
| `OnBybitSubscribe` | [TsgcWSBybitSubscribeEvent](../types/TsgcWSBybitSubscribeEvent.md) |
| `OnBybitUnSubscribe` | [TsgcWSBybitUnSubscribeEvent](../types/TsgcWSBybitUnSubscribeEvent.md) |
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
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void Initialize()` | `void` |
| `void Ping()` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `string SubscribeADLAlert(string aSymbol)` | `string` |
| `string SubscribeDcp()` | `string` |
| `string SubscribeExecution()` | `string` |
| `string SubscribeFastExecution()` | `string` |
| `string SubscribeGreek()` | `string` |
| `string SubscribeInsurance()` | `string` |
| `string SubscribeKLine(string aSymbol, TsgcBybitKLineInterval aInterval)` | `string` |
| `string SubscribeLT_KLine(string aSymbol, TsgcBybitKLineInterval aInterval)` | `string` |
| `string SubscribeLT_Nav(string aSymbol)` | `string` |
| `string SubscribeLT_Ticker(string aSymbol)` | `string` |
| `string SubscribeLiquidation(string aSymbol)` | `string` |
| `string SubscribeOrder()` | `string` |
| `string SubscribeOrderBook(string aSymbol, int aLevel)` | `string` |
| `string SubscribeOrderPriceLimit(string aSymbol)` | `string` |
| `string SubscribePosition()` | `string` |
| `string SubscribeTicker(string aSymbol)` | `string` |
| `string SubscribeTrade(string aSymbol)` | `string` |
| `string SubscribeWallet()` | `string` |
| `string UnSubscribeADLAlert(string aSymbol)` | `string` |
| `string UnSubscribeDcp()` | `string` |
| `string UnSubscribeExecution()` | `string` |
| `string UnSubscribeFastExecution()` | `string` |
| `string UnSubscribeGreek()` | `string` |
| `string UnSubscribeInsurance()` | `string` |
| `string UnSubscribeKLine(string aSymbol, TsgcBybitKLineInterval aInterval)` | `string` |
| `string UnSubscribeLT_KLine(string aSymbol, TsgcBybitKLineInterval aInterval)` | `string` |
| `string UnSubscribeLT_Nav(string aSymbol)` | `string` |
| `string UnSubscribeLT_Ticker(string aSymbol)` | `string` |
| `string UnSubscribeLiquidation(string aSymbol)` | `string` |
| `string UnSubscribeOrder()` | `string` |
| `string UnSubscribeOrderBook(string aSymbol, int aLevel)` | `string` |
| `string UnSubscribeOrderPriceLimit(string aSymbol)` | `string` |
| `string UnSubscribePosition()` | `string` |
| `string UnSubscribeTicker(string aSymbol)` | `string` |
| `string UnSubscribeTrade(string aSymbol)` | `string` |
| `string UnSubscribeWallet()` | `string` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

