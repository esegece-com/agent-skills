# TsgcWSAPI_Kraken_V2

unit: sgcWebSocket_APIs
Edition: Standard

Add `sgcWebSocket_APIs` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` |
| `Kraken: TsgcWSKrakenV2_Options` | [TsgcWSKrakenV2_Options](../types/TsgcWSKrakenV2_Options.md) | `__property TsgcWSKrakenV2_Options * Kraken;` |
| `RawMessages: Boolean` | `Boolean` | `__property bool RawMessages;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |
| `REST_API: TsgcHTTP_API_Kraken_Rest` | [TsgcHTTP_API_Kraken_Rest](../types/TsgcHTTP_API_Kraken_Rest.md) | `__property TsgcHTTP_API_Kraken_Rest * REST_API;` |
| `FormatCurrency: String` | `String` | `__property UnicodeString FormatCurrency;` |
| `Throttle: TsgcWSAPIThrottle_Options` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) | `__property TsgcWSAPIThrottle_Options * Throttle;` |
| `URL: String (read-only)` | `String` | `__property UnicodeString URL /* read-only */;` |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` |
| `OnKrakenV2Connect: TsgcWSKrakenV2ConnectEvent` | [TsgcWSKrakenV2ConnectEvent](../types/TsgcWSKrakenV2ConnectEvent.md) | `__property TsgcWSKrakenV2ConnectEvent OnKrakenV2Connect;` |
| `OnKrakenV2Status: TsgcWSKrakenV2StatusEvent` | [TsgcWSKrakenV2StatusEvent](../types/TsgcWSKrakenV2StatusEvent.md) | `__property TsgcWSKrakenV2StatusEvent OnKrakenV2Status;` |
| `OnKrakenV2Subscribed: TsgcWSKrakenV2SubscribedEvent` | [TsgcWSKrakenV2SubscribedEvent](../types/TsgcWSKrakenV2SubscribedEvent.md) | `__property TsgcWSKrakenV2SubscribedEvent OnKrakenV2Subscribed;` |
| `OnKrakenV2UnSubscribed: TsgcWSKrakenV2UnSubscribedEvent` | [TsgcWSKrakenV2UnSubscribedEvent](../types/TsgcWSKrakenV2UnSubscribedEvent.md) | `__property TsgcWSKrakenV2UnSubscribedEvent OnKrakenV2UnSubscribed;` |
| `OnKrakenV2SubscriptionError: TsgcWSKrakenV2SubscriptionErrorEvent` | [TsgcWSKrakenV2SubscriptionErrorEvent](../types/TsgcWSKrakenV2SubscriptionErrorEvent.md) | `__property TsgcWSKrakenV2SubscriptionErrorEvent OnKrakenV2SubscriptionError;` |
| `OnKrakenV2Data: TsgcWSKrakenV2DataEvent` | [TsgcWSKrakenV2DataEvent](../types/TsgcWSKrakenV2DataEvent.md) | `__property TsgcWSKrakenV2DataEvent OnKrakenV2Data;` |
| `OnKrakenV2Heartbeat: TsgcWSKrakenV2HeartbeatEvent` | [TsgcWSKrakenV2HeartbeatEvent](../types/TsgcWSKrakenV2HeartbeatEvent.md) | `__property TsgcWSKrakenV2HeartbeatEvent OnKrakenV2Heartbeat;` |
| `OnKrakenData: TsgcWSKrakenDataEvent` | [TsgcWSKrakenDataEvent](../types/TsgcWSKrakenDataEvent.md) | `__property TsgcWSKrakenDataEvent OnKrakenData;` |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` |
| `OnKrakenHTTPException: TsgcWSKrakenHTTPExceptionEvent` | [TsgcWSKrakenHTTPExceptionEvent](../types/TsgcWSKrakenHTTPExceptionEvent.md) | `__property TsgcWSKrakenHTTPExceptionEvent OnKrakenHTTPException;` |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |

## Methods

Delphi

```pascal
function GetSymbolV2(const aSymbol: String): String;
procedure SubscribeTicker(const aSymbols: Array of Const);
procedure UnSubscribeTicker(const aSymbols: Array of Const);
procedure SubscribeBook(const aSymbols: Array of Const; aDepth: TsgcWSKrakenDepth);
procedure UnSubscribeBook(const aSymbols: Array of Const; aDepth: TsgcWSKrakenDepth);
procedure SubscribeLevel3(const aSymbols: Array of Const; aDepth: TsgcWSKrakenDepth);
procedure UnSubscribeLevel3(const aSymbols: Array of Const; aDepth: TsgcWSKrakenDepth);
procedure SubscribeOHLC(const aSymbols: Array of Const; aInterval: TsgcWSKrakenInterval);
procedure UnSubscribeOHLC(const aSymbols: Array of Const; aInterval: TsgcWSKrakenInterval);
procedure SubscribeTrade(const aSymbols: Array of Const);
procedure UnSubscribeTrade(const aSymbols: Array of Const);
procedure SubscribeInstrument;
procedure UnSubscribeInstrument;
procedure SubscribeExecutions(aSnapshot: Boolean = True);
procedure UnSubscribeExecutions;
procedure SubscribeBalances(aSnapshot: Boolean = True);
procedure UnSubscribeBalances;
procedure AddOrder(aOrder: TsgcWSKrakenV2Order);
procedure AmendOrder(const aOrderId: String; const aOrderQty: String = ''; const aLimitPrice: String = ''; const aTriggerPrice: String = ''; const aDisplayQty: String = '');
procedure EditOrder(const aOrderId, aSymbol: String; const aOrderQty: String = ''; const aLimitPrice: String = ''; const aTriggerPrice: String = '');
procedure CancelOrder(const aOrderIds: Array of Const);
procedure CancelAll;
procedure CancelAllOrdersAfter(aTimeout: Integer);
procedure BatchAdd(const aSymbol: String; const aOrders: Array of TsgcWSKrakenV2Order);
procedure BatchCancel(const aOrderIds: Array of Const);
procedure Ping;
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
UnicodeString __fastcall GetSymbolV2(const UnicodeString aSymbol);
void __fastcall SubscribeTicker(const System::TVarRec *aSymbols, const NativeInt aSymbols_High);
void __fastcall UnSubscribeTicker(const System::TVarRec *aSymbols, const NativeInt aSymbols_High);
void __fastcall SubscribeBook(const System::TVarRec *aSymbols, const NativeInt aSymbols_High, TsgcWSKrakenDepth aDepth);
void __fastcall UnSubscribeBook(const System::TVarRec *aSymbols, const NativeInt aSymbols_High, TsgcWSKrakenDepth aDepth);
void __fastcall SubscribeLevel3(const System::TVarRec *aSymbols, const NativeInt aSymbols_High, TsgcWSKrakenDepth aDepth);
void __fastcall UnSubscribeLevel3(const System::TVarRec *aSymbols, const NativeInt aSymbols_High, TsgcWSKrakenDepth aDepth);
void __fastcall SubscribeOHLC(const System::TVarRec *aSymbols, const NativeInt aSymbols_High, TsgcWSKrakenInterval aInterval);
void __fastcall UnSubscribeOHLC(const System::TVarRec *aSymbols, const NativeInt aSymbols_High, TsgcWSKrakenInterval aInterval);
void __fastcall SubscribeTrade(const System::TVarRec *aSymbols, const NativeInt aSymbols_High);
void __fastcall UnSubscribeTrade(const System::TVarRec *aSymbols, const NativeInt aSymbols_High);
void __fastcall SubscribeInstrument();
void __fastcall UnSubscribeInstrument();
void __fastcall SubscribeExecutions(bool aSnapshot = True);
void __fastcall UnSubscribeExecutions();
void __fastcall SubscribeBalances(bool aSnapshot = True);
void __fastcall UnSubscribeBalances();
void __fastcall AddOrder(TsgcWSKrakenV2Order * aOrder);
void __fastcall AmendOrder(const UnicodeString aOrderId, const UnicodeString aOrderQty = '', const UnicodeString aLimitPrice = '', const UnicodeString aTriggerPrice = '', const UnicodeString aDisplayQty = '');
void __fastcall EditOrder(const UnicodeString aOrderId, const UnicodeString aSymbol, const UnicodeString aOrderQty = '', const UnicodeString aLimitPrice = '', const UnicodeString aTriggerPrice = '');
void __fastcall CancelOrder(const System::TVarRec *aOrderIds, const NativeInt aOrderIds_High);
void __fastcall CancelAll();
void __fastcall CancelAllOrdersAfter(int aTimeout);
void __fastcall BatchAdd(const UnicodeString aSymbol, const TsgcWSKrakenV2Order * *aOrders, const NativeInt aOrders_High);
void __fastcall BatchCancel(const System::TVarRec *aOrderIds, const NativeInt aOrderIds_High);
void __fastcall Ping();
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

