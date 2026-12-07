# TsgcHTTP3Server

unit: sgcQUIC
Edition: All-Access

Add `sgcQUIC` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `H3Settings: TsgcHTTP3ServerSettings` | [TsgcHTTP3ServerSettings](../types/TsgcHTTP3ServerSettings.md) | `__property TsgcHTTP3ServerSettings * H3Settings;` | HTTP/3 protocol settings advertised to peers in the SETTINGS frame. |
| `QUICOptions: TsgcQUICServerOptions` | [TsgcQUICServerOptions](../types/TsgcQUICServerOptions.md) | `__property TsgcQUICServerOptions * QUICOptions;` | QUIC transport options, including the TLS 1.3 certificate, private key and connection limits. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |
| `Settings: TsgcHTTP3Settings (read-only)` | [TsgcHTTP3Settings](../types/TsgcHTTP3Settings.md) | `__property TsgcHTTP3Settings * Settings /* read-only */;` | Shortcut to the HTTP/3 SETTINGS the server advertises, equivalent to H3Settings.Settings. |
| `QUICMode: TsgcQUICMode (read-only)` | [TsgcQUICMode](../types/TsgcQUICMode.md) | `__property TsgcQUICMode QUICMode /* read-only */;` | Read-only. The QUIC engine the HTTP/3 server selected when it started. |
| `Connections: TObjectList<TsgcQUICServerConnection> (read-only)` | `TObjectList` | `__property TObjectList<TsgcQUICServerConnection> * Connections /* read-only */;` |  |
| `AlwaysMultiStream: Boolean` | `Boolean` | `__property bool AlwaysMultiStream;` |  |
| `LogFile: TsgcUDPLogFile` | [TsgcUDPLogFile](../types/TsgcUDPLogFile.md) | `__property TsgcUDPLogFile * LogFile;` |  |
| `WatchDog: TsgcUDPWatchDogServer_Options` | [TsgcUDPWatchDogServer_Options](../types/TsgcUDPWatchDogServer_Options.md) | `__property TsgcUDPWatchDogServer_Options * WatchDog;` |  |
| `Host: String` | `String` | `__property UnicodeString Host;` |  |
| `Port: Integer` | `Integer` | `__property int Port;` | UDP port the HTTP/3 server listens on. |
| `Bindings: TIdSocketHandles` | [TIdSocketHandles](../types/TIdSocketHandles.md) | `__property TIdSocketHandles * Bindings;` |  |
| `DTLS: Boolean` | `Boolean` | `__property bool DTLS;` |  |
| `DTLSOptions: TsgcUDPDTLS_Options` | [TsgcUDPDTLS_Options](../types/TsgcUDPDTLS_Options.md) | `__property TsgcUDPDTLS_Options * DTLSOptions;` |  |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |  |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` |  |
| `ConnectTimeout: Integer` | `Integer` | `__property int ConnectTimeout;` |  |
| `WriteTimeout: Integer` | `Integer` | `__property int WriteTimeout;` |  |
| `ReadTimeout: Integer` | `Integer` | `__property int ReadTimeout;` |  |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts or stops the HTTP/3 server listener. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnH3Request: TsgcHTTP3RequestEvent` | [TsgcHTTP3RequestEvent](../types/TsgcHTTP3RequestEvent.md) | `__property TsgcHTTP3RequestEvent OnH3Request;` | Fires when a complete HTTP/3 request is received so the application can fill the response. |
| `OnH3Connect: TsgcQUICServerConnectEvent` | [TsgcQUICServerConnectEvent](../types/TsgcQUICServerConnectEvent.md) | `__property TsgcQUICServerConnectEvent OnH3Connect;` | Fires when a client establishes an HTTP/3 connection. |
| `OnH3Disconnect: TsgcQUICServerDisconnectEvent` | [TsgcQUICServerDisconnectEvent](../types/TsgcQUICServerDisconnectEvent.md) | `__property TsgcQUICServerDisconnectEvent OnH3Disconnect;` | Fires when an HTTP/3 connection is closed. |
| `OnH3Exception: TsgcQUICServerExceptionEvent` | [TsgcQUICServerExceptionEvent](../types/TsgcQUICServerExceptionEvent.md) | `__property TsgcQUICServerExceptionEvent OnH3Exception;` | Fires when an unhandled exception occurs while serving an HTTP/3 connection. |
| `OnWebTransportSession: TsgcHTTP3WebTransportSessionEvent` | [TsgcHTTP3WebTransportSessionEvent](../types/TsgcHTTP3WebTransportSessionEvent.md) | `__property TsgcHTTP3WebTransportSessionEvent OnWebTransportSession;` | Fires when a peer requests a WebTransport session through an Extended CONNECT, so the session can be accepted or rejected. |
| `OnStartup: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStartup;` | Fires when the HTTP/3 server starts and is ready to accept connections. |
| `OnShutdown: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShutdown;` | Fires when the HTTP/3 server stops and no longer accepts connections. |
| `OnH3TunnelData: TsgcHTTP3ServerTunnelDataEvent` | [TsgcHTTP3ServerTunnelDataEvent](../types/TsgcHTTP3ServerTunnelDataEvent.md) | `__property TsgcHTTP3ServerTunnelDataEvent OnH3TunnelData;` | Fires when payload arrives on an established CONNECT tunnel stream. |
| `OnQUICStreamData: TsgcQUICServerStreamDataEvent` | [TsgcQUICServerStreamDataEvent](../types/TsgcQUICServerStreamDataEvent.md) | `__property TsgcQUICServerStreamDataEvent OnQUICStreamData;` |  |
| `OnQUICConnect: TsgcQUICServerConnectEvent` | [TsgcQUICServerConnectEvent](../types/TsgcQUICServerConnectEvent.md) | `__property TsgcQUICServerConnectEvent OnQUICConnect;` |  |
| `OnQUICDisconnect: TsgcQUICServerDisconnectEvent` | [TsgcQUICServerDisconnectEvent](../types/TsgcQUICServerDisconnectEvent.md) | `__property TsgcQUICServerDisconnectEvent OnQUICDisconnect;` |  |
| `OnQUICData: TsgcQUICServerDataEvent` | [TsgcQUICServerDataEvent](../types/TsgcQUICServerDataEvent.md) | `__property TsgcQUICServerDataEvent OnQUICData;` |  |
| `OnQUICException: TsgcQUICServerExceptionEvent` | [TsgcQUICServerExceptionEvent](../types/TsgcQUICServerExceptionEvent.md) | `__property TsgcQUICServerExceptionEvent OnQUICException;` |  |
| `OnBeforeWatchDog: TsgcUDPOnBeforeWatchDogEvent` | [TsgcUDPOnBeforeWatchDogEvent](../types/TsgcUDPOnBeforeWatchDogEvent.md) | `__property TsgcUDPOnBeforeWatchDogEvent OnBeforeWatchDog;` |  |

## Methods

Delphi

```pascal
procedure SendResponse(const aQUICConn: TsgcQUICServerConnection; aStreamId: Int64; const aResponse: TsgcHTTP3Response);
function PushPromise(const aConnection: TsgcQUICServerConnection; const aPromisedPath: string; const aPushResponse: TsgcHTTP3Response) : Boolean;
procedure SendGoAway(const aQUICConn: TsgcQUICServerConnection; aLastStreamId: Int64);
function QPACKDynamicInserts: Integer;
function QPACKBlockedResumed: Integer;
procedure TunnelSend(const aConnection: TsgcQUICServerConnection; aStreamId: Int64; const aData: TBytes);
procedure SendDatagram(const aQUICConn: TsgcQUICServerConnection; const aData: TBytes);
function ConnectionCount: Integer;
procedure Start;
procedure Stop;
procedure WriteData(const aConnection: TsgcQUICServerConnection; const aData: TBytes);
function OpenStream(const aConnection: TsgcQUICServerConnection; aUnidirectional: Boolean): TsgcQUICServerStream;
procedure WriteStreamData(const aStream: TsgcQUICServerStream; const aData: TBytes);
procedure ConcludeStream(const aConnection: TsgcQUICServerConnection; const aStream: TsgcQUICServerStream);
procedure ClearDTLS;
function AddBinding(const aIPAddress: string; aPort: Integer; const aName: string = ''): TIdSocketHandle;
function RemoveBinding(const aIPAddress: string; aPort: Integer): Boolean;
function GetBinding(const aIPAddress: string; aPort: Integer) : TIdSocketHandle;
procedure ReStart;
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
```

C++Builder

```cpp
void __fastcall SendResponse(TsgcQUICServerConnection * const aQUICConn, long long aStreamId, TsgcHTTP3Response * const aResponse);
bool __fastcall PushPromise(TsgcQUICServerConnection * const aConnection, const UnicodeString aPromisedPath, TsgcHTTP3Response * const aPushResponse);
void __fastcall SendGoAway(TsgcQUICServerConnection * const aQUICConn, long long aLastStreamId);
int __fastcall QPACKDynamicInserts();
int __fastcall QPACKBlockedResumed();
void __fastcall TunnelSend(TsgcQUICServerConnection * const aConnection, long long aStreamId, const System::DynamicArray<System::Byte> aData);
void __fastcall SendDatagram(TsgcQUICServerConnection * const aQUICConn, const System::DynamicArray<System::Byte> aData);
int __fastcall ConnectionCount();
void __fastcall Start();
void __fastcall Stop();
void __fastcall WriteData(TsgcQUICServerConnection * const aConnection, const System::DynamicArray<System::Byte> aData);
TsgcQUICServerStream * __fastcall OpenStream(TsgcQUICServerConnection * const aConnection, bool aUnidirectional);
void __fastcall WriteStreamData(TsgcQUICServerStream * const aStream, const System::DynamicArray<System::Byte> aData);
void __fastcall ConcludeStream(TsgcQUICServerConnection * const aConnection, TsgcQUICServerStream * const aStream);
void __fastcall ClearDTLS();
TIdSocketHandle * __fastcall AddBinding(const UnicodeString aIPAddress, int aPort, const UnicodeString aName = '');
bool __fastcall RemoveBinding(const UnicodeString aIPAddress, int aPort);
TIdSocketHandle * __fastcall GetBinding(const UnicodeString aIPAddress, int aPort);
void __fastcall ReStart();
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
```

| Methods | Description |
| --- | --- |
| `SendResponse` | Sends an HTTP/3 response (HEADERS and DATA frames) on a request stream. |
| `PushPromise` | Pushes an associated resource to the client (PUSH_PROMISE plus a server-initiated push stream). |
| `SendGoAway` | Sends a GOAWAY frame to gracefully wind down an HTTP/3 connection. |
| `QPACKDynamicInserts` | Reports how many QPACK dynamic-table insertions the response encoders have performed. |
| `QPACKBlockedResumed` | Reports how many request header sections were blocked on QPACK inserts and later resumed. |
| `TunnelSend` | Sends bytes back on an established CONNECT tunnel stream. |
| `SendDatagram` | Extension point for emitting a WebTransport/HTTP3 datagram. The base implementation does nothing. |
| `Start` | Starts the QUIC listener and begins accepting HTTP/3 connections. |
| `Stop` | Stops the listener and closes all active connections. |

