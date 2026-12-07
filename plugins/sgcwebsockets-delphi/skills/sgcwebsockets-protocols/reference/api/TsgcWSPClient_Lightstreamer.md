# TsgcWSPClient_Lightstreamer

unit: sgcWebSocket_Protocols
Edition: Standard

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `AdapterSet: string` | `string` | `__property UnicodeString AdapterSet;` |
| `User: string` | `string` | `__property UnicodeString User;` |
| `Password: string` | `string` | `__property UnicodeString Password;` |
| `ClientId: string` | `string` | `__property UnicodeString ClientId;` |
| `HeartBeat: TsgcLightstreamerHeartBeat` | [TsgcLightstreamerHeartBeat](../types/TsgcLightstreamerHeartBeat.md) | `__property TsgcLightstreamerHeartBeat * HeartBeat;` |
| `LightstreamerOptions: TsgcLightstreamerOptions` | [TsgcLightstreamerOptions](../types/TsgcLightstreamerOptions.md) | `__property TsgcLightstreamerOptions * LightstreamerOptions;` |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` |
| `Guid: String` | `String` | `__property UnicodeString Guid;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnLightstreamerConnect: TsgcLightstreamerConnectEvent` | [TsgcLightstreamerConnectEvent](../types/TsgcLightstreamerConnectEvent.md) | `__property TsgcLightstreamerConnectEvent OnLightstreamerConnect;` |
| `OnLightstreamerDisconnect: TsgcLightstreamerDisconnectEvent` | [TsgcLightstreamerDisconnectEvent](../types/TsgcLightstreamerDisconnectEvent.md) | `__property TsgcLightstreamerDisconnectEvent OnLightstreamerDisconnect;` |
| `OnLightstreamerException: TsgcLightstreamerExceptionEvent` | [TsgcLightstreamerExceptionEvent](../types/TsgcLightstreamerExceptionEvent.md) | `__property TsgcLightstreamerExceptionEvent OnLightstreamerException;` |
| `OnLightstreamerSubscribe: TsgcLightstreamerSubscribeEvent` | [TsgcLightstreamerSubscribeEvent](../types/TsgcLightstreamerSubscribeEvent.md) | `__property TsgcLightstreamerSubscribeEvent OnLightstreamerSubscribe;` |
| `OnLightstreamerUnsubscribe: TsgcLightstreamerUnsubscribeEvent` | [TsgcLightstreamerUnsubscribeEvent](../types/TsgcLightstreamerUnsubscribeEvent.md) | `__property TsgcLightstreamerUnsubscribeEvent OnLightstreamerUnsubscribe;` |
| `OnLightstreamerUpdate: TsgcLightstreamerUpdateEvent` | [TsgcLightstreamerUpdateEvent](../types/TsgcLightstreamerUpdateEvent.md) | `__property TsgcLightstreamerUpdateEvent OnLightstreamerUpdate;` |
| `OnLightstreamerSnapshot: TsgcLightstreamerUpdateEvent` | [TsgcLightstreamerUpdateEvent](../types/TsgcLightstreamerUpdateEvent.md) | `__property TsgcLightstreamerUpdateEvent OnLightstreamerSnapshot;` |
| `OnLightstreamerEndOfSnapshot: TsgcLightstreamerItemEvent` | [TsgcLightstreamerItemEvent](../types/TsgcLightstreamerItemEvent.md) | `__property TsgcLightstreamerItemEvent OnLightstreamerEndOfSnapshot;` |
| `OnLightstreamerClearSnapshot: TsgcLightstreamerItemEvent` | [TsgcLightstreamerItemEvent](../types/TsgcLightstreamerItemEvent.md) | `__property TsgcLightstreamerItemEvent OnLightstreamerClearSnapshot;` |
| `OnLightstreamerOverflow: TsgcLightstreamerOverflowEvent` | [TsgcLightstreamerOverflowEvent](../types/TsgcLightstreamerOverflowEvent.md) | `__property TsgcLightstreamerOverflowEvent OnLightstreamerOverflow;` |
| `OnLightstreamerMessage: TsgcLightstreamerMessageEvent` | [TsgcLightstreamerMessageEvent](../types/TsgcLightstreamerMessageEvent.md) | `__property TsgcLightstreamerMessageEvent OnLightstreamerMessage;` |
| `OnLightstreamerLoop: TsgcLightstreamerLoopEvent` | [TsgcLightstreamerLoopEvent](../types/TsgcLightstreamerLoopEvent.md) | `__property TsgcLightstreamerLoopEvent OnLightstreamerLoop;` |
| `OnLightstreamerEnd: TsgcLightstreamerDisconnectEvent` | [TsgcLightstreamerDisconnectEvent](../types/TsgcLightstreamerDisconnectEvent.md) | `__property TsgcLightstreamerDisconnectEvent OnLightstreamerEnd;` |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` |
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
function CreateSession(const aOptions: TsgcLightstreamerMethodOptions_SessionOpen = nil): TsgcLightstreamerSession;
function Subscribe(const aName, aGroup, aSchema: string; const aMode: TsgcLightstreamerMode; const aOptions: TsgcLightstreamerMethodOptions_Subscribe = nil): TsgcLightstreamerSubscription;
function Unsubscribe(const aName: string): Boolean;
function SendMessage(const aSequence, aPayload: string): Boolean;
procedure DestroySession;
procedure Ping;
procedure WriteData(const aText: String);
procedure WriteData(aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

C++Builder

```cpp
TsgcLightstreamerSession * __fastcall CreateSession(TsgcLightstreamerMethodOptions_SessionOpen * const aOptions = nil);
TsgcLightstreamerSubscription * __fastcall Subscribe(const UnicodeString aName, const UnicodeString aGroup, const UnicodeString aSchema, const TsgcLightstreamerMode aMode, TsgcLightstreamerMethodOptions_Subscribe * const aOptions = nil);
bool __fastcall Unsubscribe(const UnicodeString aName);
bool __fastcall SendMessage(const UnicodeString aSequence, const UnicodeString aPayload);
void __fastcall DestroySession();
void __fastcall Ping();
void __fastcall WriteData(const UnicodeString aText);
void __fastcall WriteData(TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall QueueClear();
```

