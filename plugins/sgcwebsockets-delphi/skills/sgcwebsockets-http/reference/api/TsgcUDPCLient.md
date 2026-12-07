# TsgcUDPCLient

unit: sgcP2P
Edition: Standard

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcUDPClient implements the UDP Client based on Indy library.

TsgcUDPClient implements the UDP Client based on Indy library.

UDP is a connectionless protocol where there is no assurance that message sent arrive to the destination but opposite to TCP protocol, it's much faster.

**1.** Drop a **TsgcUDPClient** component onto the form

**2.** Set **Host** and **Port** (default is 80) to connect to an available UDP Server.

```pascal
    oClient := TsgcUDPClient.Create(nil);
    oClient.Host := '127.0.0.1';
    oClient.Port := 80;
```

```cpp
    oClient = new TsgcUDPCLient();
    oClient->Host = "127.0.0.1";
    oClient->Port = 80;
```

**3.** You can connect through an HTTP Proxy Server, you need to define proxy properties:

**Host:** proxy server hostname.

**Port:** proxy server port number.

**Username:** username for authentication, leave blank for anonymous.

**Password:** password for authentication, leave blank for anonymous.

**4.** If you want, you can handle the events

**5.** Call **WriteData** method to send any message to the UDP server.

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
procedure WriteData(const aIPAddress: string; aPort: Word; const aValue: TBytes);
procedure WriteData(const aValue: string);
procedure WriteData(const aValue: TBytes);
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
void __fastcall WriteData(const UnicodeString aIPAddress, unsigned short aPort, const System::DynamicArray<System::Byte> aValue);
void __fastcall WriteData(const UnicodeString aValue);
void __fastcall WriteData(const System::DynamicArray<System::Byte> aValue);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
```

| Methods | Description |
| --- | --- |
| `ClearDTLS` | Discards the cached DTLS session state so the next datagram triggers a fresh DTLS handshake. |
| `WriteData` | Sends a single UDP datagram to an explicit destination address and port. |

## Method details

### ClearDTLS

Discards the cached DTLS session state so the next datagram triggers a fresh DTLS handshake.

```pascal
procedure ClearDTLS;
```

```cpp
void __fastcall ClearDTLS();
```

**Remarks**

After the first encrypted datagram is sent, the client reuses the negotiated DTLS session keys for all subsequent traffic. Call ClearDTLS to force the client to forget those keys and perform a new handshake on the next WriteData call; this is required when the destination peer (Host/Port) has changed, when DTLSOptions have been modified, or when the session has expired on the remote side. The method has no effect when DTLS is disabled and is safe to call at any time.

**Example**

```pascal
oClient.ClearDTLS;
oClient.Host := 'other-server.example.com';
oClient.WriteData('hello');
```

### WriteData

Sends a single UDP datagram to an explicit destination address and port.

```pascal
procedure WriteData(const aIPAddress: string; aPort: Word; const aValue: string);
procedure WriteData(const aIPAddress: string; aPort: Word; const aValue: TBytes);
procedure WriteData(const aValue: string);
procedure WriteData(const aValue: TBytes);
```

```cpp
void __fastcall WriteData(const UnicodeString aIPAddress, unsigned short aPort, const UnicodeString aValue);
void __fastcall WriteData(const UnicodeString aIPAddress, unsigned short aPort, const System::DynamicArray<System::Byte> aValue);
void __fastcall WriteData(const UnicodeString aValue);
void __fastcall WriteData(const System::DynamicArray<System::Byte> aValue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIPAddress` | `const string` | Destination IPv4/IPv6 address or DNS name. Overrides the Host property for this call only. |
| `aPort` | `Word` | Destination UDP port in the range 1 to 65535. Overrides the Port property for this call only. |
| `aValue` | `const string` | Text payload. Encoded as UTF-8 bytes before being transmitted. |

**Remarks**

Sends the string payload as a single UDP datagram to the specified address, without altering the Host/Port properties. This overload is convenient for broadcasting text messages, replying to a previously received peer, or targeting multiple hosts from one client instance. When DTLS is enabled, the datagram is encrypted with the currently cached DTLS session.

Sends a binary buffer as a single UDP datagram to the specified address and port. Use this form when the payload is not text (for example, serialized protocol frames, audio samples or media) so that no character-set conversion is applied. Datagram size should be kept below the path MTU (typically 1472 bytes on IPv4 Ethernet) to avoid IP fragmentation.

**Example**

```pascal
oClient.WriteData('192.168.1.10', 5000, 'hello');
```

```pascal
var vBytes: TBytes;
begin
  vBytes := TEncoding.UTF8.GetBytes('ping');
  oClient.WriteData('192.168.1.10', 5000, vBytes);
end;
```

