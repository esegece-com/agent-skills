# TsgcUDPServer

unit: sgcP2P
Edition: Professional

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts or stops the UDP listener; read to query whether the server is currently bound and accepting datagrams. |
| `Host: String` | `String` | `__property UnicodeString Host;` | Local IP address the server listens on when Bindings is empty; leave blank to accept on every interface. |
| `Port: Integer` | `Integer` | `__property int Port;` | Local UDP port the server listens on when Bindings is empty. |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` | Selects the IP stack (IPv4 or IPv6) used by the UDP listener when a binding is created from Host and Port. |
| `Bindings: TIdSocketHandles` | [TIdSocketHandles](../types/TIdSocketHandles.md) | `__property TIdSocketHandles * Bindings;` | Collection of local IP/port endpoints that the server listens on for incoming UDP datagrams. |
| `LogFile: TsgcUDPLogFile` | [TsgcUDPLogFile](../types/TsgcUDPLogFile.md) | `__property TsgcUDPLogFile * LogFile;` | Writes every datagram received and sent by the server to a plain-text log file for diagnostics. |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Controls how received-datagram, exception and lifecycle events are dispatched to the main thread. |
| `WatchDog: TsgcUDPWatchDogServer_Options` | [TsgcUDPWatchDogServer_Options](../types/TsgcUDPWatchDogServer_Options.md) | `__property TsgcUDPWatchDogServer_Options * WatchDog;` | Automatic listener-recovery monitor that restarts the server after unexpected shutdowns or missed heartbeats. |
| `DTLS: Boolean` | `Boolean` | `__property bool DTLS;` | Enables Datagram TLS (DTLS) to encrypt the UDP traffic received and sent by this server. |
| `DTLSOptions: TsgcUDPDTLS_Options` | [TsgcUDPDTLS_Options](../types/TsgcUDPDTLS_Options.md) | `__property TsgcUDPDTLS_Options * DTLSOptions;` | Certificate, verification and OpenSSL settings applied when DTLS is enabled on the server. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets library version that built this component. |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |  |
| `ConnectTimeout: Integer` | `Integer` | `__property int ConnectTimeout;` |  |
| `WriteTimeout: Integer` | `Integer` | `__property int WriteTimeout;` |  |
| `ReadTimeout: Integer` | `Integer` | `__property int ReadTimeout;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnStartup: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStartup;` | Fires once the UDP listener is bound and ready to accept datagrams. |
| `OnShutdown: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShutdown;` | Fires once the UDP listener has stopped and no further datagrams will be accepted. |
| `OnUDPRead: TsgcUDPReadEvent` | [TsgcUDPReadEvent](../types/TsgcUDPReadEvent.md) | `__property TsgcUDPReadEvent OnUDPRead;` | Fires once per incoming UDP datagram, exposing the raw payload and the sender's IP/port. |
| `OnUDPException: TsgcUDPExceptionEvent` | [TsgcUDPExceptionEvent](../types/TsgcUDPExceptionEvent.md) | `__property TsgcUDPExceptionEvent OnUDPException;` | Fires when the UDP listener thread catches an unhandled exception while receiving or sending datagrams. |
| `OnBeforeWatchDog: TsgcUDPOnBeforeWatchDogEvent` | [TsgcUDPOnBeforeWatchDogEvent](../types/TsgcUDPOnBeforeWatchDogEvent.md) | `__property TsgcUDPOnBeforeWatchDogEvent OnBeforeWatchDog;` | Fires before each WatchDog cycle so the application can inspect state and optionally suppress the automatic restart. |
| `OnDTLSVerifyPeer: TsgcUDPDTLSVerifyPeerEvent` | [TsgcUDPDTLSVerifyPeerEvent](../types/TsgcUDPDTLSVerifyPeerEvent.md) | `__property TsgcUDPDTLSVerifyPeerEvent OnDTLSVerifyPeer;` | Fires during the DTLS handshake so the server can inspect and accept or reject the client certificate. |

## Methods

Delphi

```pascal
procedure ClearDTLS;
function AddBinding(const aIPAddress: string; aPort: Integer; const aName: string = ''): TIdSocketHandle;
function RemoveBinding(const aIPAddress: string; aPort: Integer): Boolean;
function GetBinding(const aIPAddress: string; aPort: Integer) : TIdSocketHandle;
procedure Start;
procedure Stop;
procedure ReStart;
procedure WriteData(const aIP: string; aPort: Word; const aValue: string);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
```

C++Builder

```cpp
void __fastcall ClearDTLS();
TIdSocketHandle * __fastcall AddBinding(const UnicodeString aIPAddress, int aPort, const UnicodeString aName = '');
bool __fastcall RemoveBinding(const UnicodeString aIPAddress, int aPort);
TIdSocketHandle * __fastcall GetBinding(const UnicodeString aIPAddress, int aPort);
void __fastcall Start();
void __fastcall Stop();
void __fastcall ReStart();
void __fastcall WriteData(const UnicodeString aIP, unsigned short aPort, const UnicodeString aValue);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
```

| Methods | Description |
| --- | --- |
| `ClearDTLS` | Discards the cached DTLS session state so the next datagram triggers a fresh DTLS handshake with every peer. |
| `AddBinding` | Adds a new listening endpoint (IP/port) to the server without restarting the currently active bindings. |
| `RemoveBinding` | Removes the listening endpoint matching the given IP/port and closes its socket without stopping the server. |
| `Start` | Starts the server from a secondary thread so the calling thread is not blocked while bindings are opened. |
| `Stop` | Stops the server from a secondary thread so the calling thread is not blocked while the listener is torn down. |
| `ReStart` | Stops and then restarts the server from a secondary thread, useful after changing bindings or ports at runtime. |
| `WriteData` | Sends a single UDP datagram from the server to a specific peer address and port, optionally from a chosen local binding. |

