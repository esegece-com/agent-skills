# TsgcQUICClient

unit: sgcQUIC
Edition: All-Access

Add `sgcQUIC` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Opens or closes the QUIC connection to the remote server. |
| `Host: String` | `String` | `__property UnicodeString Host;` | IP address or DNS name of the QUIC server the client will connect to. |
| `Port: Integer` | `Integer` | `__property int Port;` | UDP port used to connect to the QUIC server. |
| `QUICOptions: TsgcQUICClient_Options` | [TsgcQUICClient_Options](../types/TsgcQUICClient_Options.md) | `__property TsgcQUICClient_Options * QUICOptions;` | Transport tuning for the QUIC connection, exposed through a single Settings sub-object. |
| `SSLQUIC: Boolean` | `Boolean` | `__property bool SSLQUIC;` | Enables the TLS 1.3 secure layer that QUIC requires. |
| `SSLQUICOptions: TsgcSSLQUICClient_Options` | [TsgcSSLQUICClient_Options](../types/TsgcSSLQUICClient_Options.md) | `__property TsgcSSLQUICClient_Options * SSLQUICOptions;` | TLS 1.3 settings for the QUIC connection: certificates, peer verification, handshake timeout and the OpenSSL backend. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only version of the sgcWebSockets library the component was built with. |
| `Proxy: TsgcUDPProxy_Options` | [TsgcUDPProxy_Options](../types/TsgcUDPProxy_Options.md) | `__property TsgcUDPProxy_Options * Proxy;` | Routes the underlying UDP socket through a SOCKS proxy server. |
| `LogFile: TsgcUDPLogFile` | [TsgcUDPLogFile](../types/TsgcUDPLogFile.md) | `__property TsgcUDPLogFile * LogFile;` | Writes the raw UDP datagrams exchanged with the QUIC server to a text file for debugging. |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` | Address family of the inherited Indy UDP socket. The QUIC connection picks its own family from Host, so this property does not change it. |
| `DTLS: Boolean` | `Boolean` | `__property bool DTLS;` |  |
| `DTLSOptions: TsgcUDPDTLSClient_Options` | [TsgcUDPDTLSClient_Options](../types/TsgcUDPDTLSClient_Options.md) | `__property TsgcUDPDTLSClient_Options * DTLSOptions;` |  |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |  |
| `UDPMode: TsgcUDPMode` | [TsgcUDPMode](../types/TsgcUDPMode.md) | `__property TsgcUDPMode UDPMode;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnQUICConnect: TsgcQUICConnectEvent` | [TsgcQUICConnectEvent](../types/TsgcQUICConnectEvent.md) | `__property TsgcQUICConnectEvent OnQUICConnect;` | Fires once the QUIC connection has been established and the client is ready to send data. |
| `OnQUICDisconnect: TsgcQUICDisconnectEvent` | [TsgcQUICDisconnectEvent](../types/TsgcQUICDisconnectEvent.md) | `__property TsgcQUICDisconnectEvent OnQUICDisconnect;` | Fires when the QUIC connection has been closed, reporting the close code and reason. |
| `OnQUICException: TsgcQUICExceptionEvent` | [TsgcQUICExceptionEvent](../types/TsgcQUICExceptionEvent.md) | `__property TsgcQUICExceptionEvent OnQUICException;` | Fires when an exception is raised on the QUIC connection so the application can handle it instead of losing it. |
| `OnQUICStreamData: TsgcQUICClientStreamDataEvent` | [TsgcQUICClientStreamDataEvent](../types/TsgcQUICClientStreamDataEvent.md) | `__property TsgcQUICClientStreamDataEvent OnQUICStreamData;` | Fires with the bytes read from an additional QUIC stream once multi-stream mode has been enabled. |

## Methods

Delphi

```pascal
function Connect(const aTimeout: Integer = 10000): Boolean;
function Disconnect(const aTimeout: Integer = 10000): Boolean;
function Connected: Boolean;
procedure Start;
procedure Stop;
procedure ClearSSLQUIC;
procedure WriteData(const aValue: String);
procedure EnableMultiStream;
function OpenStream(aUnidirectional: Boolean = False): TsgcQUICClientStream;
procedure WriteStreamData(const aStream: TsgcQUICClientStream; const aData: TBytes);
procedure AddCommand(const aCommand: TsgcUDPCommands);
procedure AddBytes(const ABytes: TIdBytes);
procedure ClearDTLS;
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
```

C++Builder

```cpp
bool __fastcall Connect(const int aTimeout = 10000);
bool __fastcall Disconnect(const int aTimeout = 10000);
bool __fastcall Connected();
void __fastcall Start();
void __fastcall Stop();
void __fastcall ClearSSLQUIC();
void __fastcall WriteData(const UnicodeString aValue);
void __fastcall EnableMultiStream();
TsgcQUICClientStream * __fastcall OpenStream(bool aUnidirectional = False);
void __fastcall WriteStreamData(TsgcQUICClientStream * const aStream, const System::DynamicArray<System::Byte> aData);
void __fastcall AddCommand(const TsgcUDPCommands aCommand);
void __fastcall AddBytes(const TIdBytes ABytes);
void __fastcall ClearDTLS();
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
```

| Methods | Description |
| --- | --- |
| `Connect` | Opens the QUIC connection to the server and blocks until it is established or the timeout expires. |
| `Disconnect` | Closes the QUIC connection to the server. |
| `Connected` | Returns whether the QUIC connection is currently established. |
| `Start` | Starts the background client thread and begins connecting without blocking. |
| `Stop` | Stops the background client thread and closes the connection. |
| `ClearSSLQUIC` | Releases the TLS 1.3 session and the cached secure-connection state of the QUIC connection. |
| `WriteData` | Sends data to the server over the default QUIC stream. |
| `EnableMultiStream` | Switches the live connection into multi-stream mode so peer-opened streams are harvested and OnQUICStreamData fires. |
| `OpenStream` | Opens a new client-initiated QUIC stream on the active connection and returns its wrapper. |
| `WriteStreamData` | Writes application bytes to a specific QUIC stream opened with OpenStream. |

