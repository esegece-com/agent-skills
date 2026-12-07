# TsgcUDPCLient

unit: sgcP2P
Edition: Standard

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Host: String` | `String` | `__property UnicodeString Host;` | IP address or DNS hostname of the destination UDP peer or server. |
| `Port: Integer` | `Integer` | `__property int Port;` | UDP port number of the destination peer or server. |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` | Selects the IP stack (IPv4 or IPv6) used by the UDP socket. |
| `LogFile: TsgcUDPLogFile` | [TsgcUDPLogFile](../types/TsgcUDPLogFile.md) | `__property TsgcUDPLogFile * LogFile;` | Writes every datagram sent and received to a plain-text log file for diagnostics. |
| `Proxy: TsgcUDPProxy_Options` | [TsgcUDPProxy_Options](../types/TsgcUDPProxy_Options.md) | `__property TsgcUDPProxy_Options * Proxy;` | Optional SOCKS5 proxy through which UDP datagrams are tunneled. |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Controls how received-datagram and exception events are dispatched to the main thread. |
| `DTLS: Boolean` | `Boolean` | `__property bool DTLS;` | Enables Datagram TLS (DTLS) to encrypt the UDP traffic sent and received by this client. |
| `DTLSOptions: TsgcUDPDTLSClient_Options` | [TsgcUDPDTLSClient_Options](../types/TsgcUDPDTLSClient_Options.md) | `__property TsgcUDPDTLSClient_Options * DTLSOptions;` | Certificate, verification and OpenSSL settings applied when DTLS is enabled. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets library version that built this component. |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |  |
| `UDPMode: TsgcUDPMode` | [TsgcUDPMode](../types/TsgcUDPMode.md) | `__property TsgcUDPMode UDPMode;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnUDPRead: TsgcUDPReadEvent` | [TsgcUDPReadEvent](../types/TsgcUDPReadEvent.md) | `__property TsgcUDPReadEvent OnUDPRead;` | Fires when an incoming UDP datagram has been received from the peer. |
| `OnUDPException: TsgcUDPExceptionEvent` | [TsgcUDPExceptionEvent](../types/TsgcUDPExceptionEvent.md) | `__property TsgcUDPExceptionEvent OnUDPException;` | Fires when the UDP reader thread catches an unhandled exception. |
| `OnDTLSVerifyPeer: TsgcUDPDTLSVerifyPeerEvent` | [TsgcUDPDTLSVerifyPeerEvent](../types/TsgcUDPDTLSVerifyPeerEvent.md) | `__property TsgcUDPDTLSVerifyPeerEvent OnDTLSVerifyPeer;` | Fires during the DTLS handshake so the application can inspect and accept or reject the peer certificate. |

## Methods

Delphi

```pascal
procedure AddCommand(const aCommand: TsgcUDPCommands);
procedure AddBytes(const ABytes: TIdBytes);
procedure ClearDTLS;
procedure WriteData(const aIPAddress: string; aPort: Word; const aValue: string);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
```

C++Builder

```cpp
void __fastcall AddCommand(const TsgcUDPCommands aCommand);
void __fastcall AddBytes(const TIdBytes ABytes);
void __fastcall ClearDTLS();
void __fastcall WriteData(const UnicodeString aIPAddress, unsigned short aPort, const UnicodeString aValue);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
```

| Methods | Description |
| --- | --- |
| `ClearDTLS` | Discards the cached DTLS session state so the next datagram triggers a fresh DTLS handshake. |
| `WriteData` | Sends a single UDP datagram to an explicit destination address and port. |

