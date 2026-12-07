# TsgcUDPClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcP2P

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcUDPClient implements the UDP Client based on Indy library.

TsgcUDPClient implements the UDP Client based on Indy library.

UDP is a connectionless protocol where there is no assurance that message sent arrive to the destination but opposite to TCP protocol, it's much faster.

**1.** Drop a **TsgcUDPClient** component onto the form

**2.** Set **Host** and **Port** (default is 80) to connect to an available UDP Server.

```csharp
    oClient = new TsgcUDPCLient();
    oClient.Host = "127.0.0.1";
    oClient.Port = 80;
```

**3****.** You can connect through an HTTP Proxy Server, you need to define proxy properties:

**Host:** proxy server hostname.

**Port:** proxy server port number.

**Username:** username for authentication, leave blank for anonymous.

**Password:** password for authentication, leave blank for anonymous.

**4.** If you want, you can handle the events

**5.** Call **WriteData** method to send any message to the UDP server.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool DTLS { get; set; }` | `bool` | Enables Datagram TLS (DTLS) to encrypt the UDP traffic sent and received by this client. |
| `TsgcUDPDTLSClient_Options DTLSOptions { get; set; }` | [TsgcUDPDTLSClient_Options](../types/TsgcUDPDTLSClient_Options.md) | Certificate, verification and OpenSSL settings applied when DTLS is enabled. |
| `string Host { get; set; }` | `string` | IP address or DNS hostname of the destination UDP peer or server. |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](../types/TwsIPVersion.md) | Selects the IP stack (IPv4 or IPv6) used by the UDP socket. |
| `string LastError { get; }` | `string` | |
| `TsgcUDPLogFile LogFile { get; set; }` | [TsgcUDPLogFile](../types/TsgcUDPLogFile.md) | Writes every datagram sent and received to a plain-text log file for diagnostics. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | Controls how received-datagram and exception events are dispatched to the main thread. |
| `int Port { get; set; }` | `int` | UDP port number of the destination peer or server. |
| `TsgcUDPProxy_Options Proxy { get; set; }` | [TsgcUDPProxy_Options](../types/TsgcUDPProxy_Options.md) | Optional SOCKS5 proxy through which UDP datagrams are tunneled. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcUDPRetransmissionClient_Options RetransmissionOptions { get; }` | [TsgcUDPRetransmissionClient_Options](../types/TsgcUDPRetransmissionClient_Options.md) | |
| `TsgcUDPMode UDPMode { get; set; }` | [TsgcUDPMode](../types/TsgcUDPMode.md) | |
| `bool UseNagle { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets library version that built this component. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDTLSVerifyPeer` | [TsgcUDPDTLSVerifyPeerEvent](../types/TsgcUDPDTLSVerifyPeerEvent.md) | Fires during the DTLS handshake so the application can inspect and accept or reject the peer certificate. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnUDPException` | [TsgcUDPExceptionEvent](../types/TsgcUDPExceptionEvent.md) | Fires when the UDP reader thread catches an unhandled exception. |
| `OnUDPRead` | [TsgcUDPReadEvent](../types/TsgcUDPReadEvent.md) | Fires when an incoming UDP datagram has been received from the peer. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddBytes(byte[] aBytes)` | `void` | |
| `void AddCommand(TsgcUDPCommands aCommand)` | `void` | |
| `void ClearDTLS()` | `void` | Discards the cached DTLS session state so the next datagram triggers a fresh DTLS handshake. |
| `void Close()` | `void` | |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `void QueueClear()` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void WriteData(string aValue)` | `void` | Sends a single UDP datagram to an explicit destination address and port. |
| `void WriteData(byte[] aValue)` | `void` | Sends a single UDP datagram to an explicit destination address and port. |
| `void WriteData(string aIPAddress, int aPort, string aValue)` | `void` | Sends a single UDP datagram to an explicit destination address and port. |
| `void WriteData(string aIPAddress, int aPort, byte[] aValue)` | `void` | Sends a single UDP datagram to an explicit destination address and port. |

## Method details

### ClearDTLS

Discards the cached DTLS session state so the next datagram triggers a fresh DTLS handshake.

```csharp
void ClearDTLS();
```

**Remarks**

After the first encrypted datagram is sent, the client reuses the negotiated DTLS session keys for all subsequent traffic. Call ClearDTLS to force the client to forget those keys and perform a new handshake on the next WriteData call; this is required when the destination peer (Host/Port) has changed, when DTLSOptions have been modified, or when the session has expired on the remote side. The method has no effect when DTLS is disabled and is safe to call at any time.

### WriteData

Sends a single UDP datagram to an explicit destination address and port.

```csharp
void WriteData(string aValue);
void WriteData(byte[] aValue);
void WriteData(string aIPAddress, int aPort, string aValue);
void WriteData(string aIPAddress, int aPort, byte[] aValue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIPAddress` | `string` | Destination IPv4/IPv6 address or DNS name. Overrides the Host property for this call only. |
| `aPort` | `int` | Destination UDP port in the range 1 to 65535. Overrides the Port property for this call only. |
| `aValue` | `string` | Text payload. Encoded as UTF-8 bytes before being transmitted. |

**Remarks**

Sends the string payload as a single UDP datagram to the specified address, without altering the Host/Port properties. This overload is convenient for broadcasting text messages, replying to a previously received peer, or targeting multiple hosts from one client instance. When DTLS is enabled, the datagram is encrypted with the currently cached DTLS session.

Sends a binary buffer as a single UDP datagram to the specified address and port. Use this form when the payload is not text (for example, serialized protocol frames, audio samples or media) so that no character-set conversion is applied. Datagram size should be kept below the path MTU (typically 1472 bytes on IPv4 Ethernet) to avoid IP fragmentation.

