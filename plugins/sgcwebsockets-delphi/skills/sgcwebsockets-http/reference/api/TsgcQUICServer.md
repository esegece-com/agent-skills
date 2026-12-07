# TsgcQUICServer

unit: sgcQUIC
Edition: All-Access

Add `sgcQUIC` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `QUICOptions: TsgcQUICServerOptions` | [TsgcQUICServerOptions](../types/TsgcQUICServerOptions.md) | `__property TsgcQUICServerOptions * QUICOptions;` | Server configuration: the mandatory TLS certificate and private key, and the connection limit. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | The sgcWebSockets library version this component was built from. |
| `QUICMode: TsgcQUICMode (read-only)` | [TsgcQUICMode](../types/TsgcQUICMode.md) | `__property TsgcQUICMode QUICMode /* read-only */;` | Read-only. The QUIC engine the server selected when it started. |
| `Connections: TObjectList<TsgcQUICServerConnection> (read-only)` | `TObjectList` | `__property TObjectList<TsgcQUICServerConnection> * Connections /* read-only */;` | The list of QUIC connections currently accepted by the server. |
| `AlwaysMultiStream: Boolean` | `Boolean` | `__property bool AlwaysMultiStream;` | Enables multi-stream mode, so the server accepts and reads every stream the peer opens, not just the first one. |
| `LogFile: TsgcUDPLogFile` | [TsgcUDPLogFile](../types/TsgcUDPLogFile.md) | `__property TsgcUDPLogFile * LogFile;` |  |
| `WatchDog: TsgcUDPWatchDogServer_Options` | [TsgcUDPWatchDogServer_Options](../types/TsgcUDPWatchDogServer_Options.md) | `__property TsgcUDPWatchDogServer_Options * WatchDog;` |  |
| `Host: String` | `String` | `__property UnicodeString Host;` | Bind address for the listener. It accepts an IPv4 address, an IPv6 address or a host name, and binds every interface when it is left empty. |
| `Port: Integer` | `Integer` | `__property int Port;` | UDP port the server binds to and listens on for incoming QUIC connections. |
| `Bindings: TIdSocketHandles` | [TIdSocketHandles](../types/TIdSocketHandles.md) | `__property TIdSocketHandles * Bindings;` |  |
| `DTLS: Boolean` | `Boolean` | `__property bool DTLS;` |  |
| `DTLSOptions: TsgcUDPDTLS_Options` | [TsgcUDPDTLS_Options](../types/TsgcUDPDTLS_Options.md) | `__property TsgcUDPDTLS_Options * DTLSOptions;` |  |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |  |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` |  |
| `ConnectTimeout: Integer` | `Integer` | `__property int ConnectTimeout;` |  |
| `WriteTimeout: Integer` | `Integer` | `__property int WriteTimeout;` |  |
| `ReadTimeout: Integer` | `Integer` | `__property int ReadTimeout;` |  |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Reports and drives the QUIC listener. Setting it is equivalent to calling Start or Stop. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnQUICConnect: TsgcQUICServerConnectEvent` | [TsgcQUICServerConnectEvent](../types/TsgcQUICServerConnectEvent.md) | `__property TsgcQUICServerConnectEvent OnQUICConnect;` | Fires when a new QUIC connection has been accepted and its first stream is ready. |
| `OnQUICDisconnect: TsgcQUICServerDisconnectEvent` | [TsgcQUICServerDisconnectEvent](../types/TsgcQUICServerDisconnectEvent.md) | `__property TsgcQUICServerDisconnectEvent OnQUICDisconnect;` | Fires when a QUIC connection has been closed, reporting the error code and reason. |
| `OnQUICData: TsgcQUICServerDataEvent` | [TsgcQUICServerDataEvent](../types/TsgcQUICServerDataEvent.md) | `__property TsgcQUICServerDataEvent OnQUICData;` | Fires when application data is received from a peer over its default QUIC stream. |
| `OnQUICException: TsgcQUICServerExceptionEvent` | [TsgcQUICServerExceptionEvent](../types/TsgcQUICServerExceptionEvent.md) | `__property TsgcQUICServerExceptionEvent OnQUICException;` | Fires when an unhandled exception occurs while servicing a QUIC connection or the listener. |
| `OnStartup: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStartup;` | Fires when the server has started listening for QUIC connections. |
| `OnShutdown: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShutdown;` | Fires when the server has stopped listening and released its resources. |
| `OnQUICStreamData: TsgcQUICServerStreamDataEvent` | [TsgcQUICServerStreamDataEvent](../types/TsgcQUICServerStreamDataEvent.md) | `__property TsgcQUICServerStreamDataEvent OnQUICStreamData;` | Fires with bytes read from an additional QUIC stream, tagged with its stream id. Requires multi-stream mode. |
| `OnBeforeWatchDog: TsgcUDPOnBeforeWatchDogEvent` | [TsgcUDPOnBeforeWatchDogEvent](../types/TsgcUDPOnBeforeWatchDogEvent.md) | `__property TsgcUDPOnBeforeWatchDogEvent OnBeforeWatchDog;` |  |

## Methods

Delphi

```pascal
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
| `ConnectionCount` | Returns the number of QUIC connections the server is currently tracking. |
| `Start` | Loads OpenSSL, creates the QUIC listener and begins accepting incoming connections. |
| `Stop` | Stops listening, closes every active connection and releases the QUIC listener. |
| `WriteData` | Sends application bytes to a connected peer over its default QUIC stream. |
| `OpenStream` | Opens a new server-initiated QUIC stream on an existing connection. |
| `WriteStreamData` | Writes application bytes to one specific QUIC stream. |

