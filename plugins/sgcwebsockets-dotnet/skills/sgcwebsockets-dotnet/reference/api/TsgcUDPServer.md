# TsgcUDPServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcP2P

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcUDPServer implements the UDP Server based on Indy library.

TsgcUDPServer implements the UDP Server based on Indy library.

UDP it's a connection less protocol where there is no assurance that message sent arrive to the destination but opposite to TCP protocol, it's much faster.

**1.** Drop a **TsgcUDPServer** component onto the form

**2.** Set the listening **Port**.

```csharp
    oClient = new TsgcUDPServer();
    oClient.Port = 80;
```

**3.** To **start** the server, set the property **Active = true**.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Starts or stops the UDP listener; read to query whether the server is currently bound and accepting datagrams. |
| `TsgcWSBindings Bindings { get; set; }` | [TsgcWSBindings](../types/TsgcWSBindings.md) | Collection of local IP/port endpoints that the server listens on for incoming UDP datagrams. |
| `int ConnectTimeout { get; set; }` | `int` | |
| `bool DTLS { get; set; }` | `bool` | Enables Datagram TLS (DTLS) to encrypt the UDP traffic received and sent by this server. |
| `TsgcUDPDTLS_Options DTLSOptions { get; set; }` | [TsgcUDPDTLS_Options](../types/TsgcUDPDTLS_Options.md) | Certificate, verification and OpenSSL settings applied when DTLS is enabled on the server. |
| `string Host { get; set; }` | `string` | Local IP address the server listens on when Bindings is empty; leave blank to accept on every interface. |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](../types/TwsIPVersion.md) | Selects the IP stack (IPv4 or IPv6) used by the UDP listener when a binding is created from Host and Port. |
| `string LastError { get; }` | `string` | |
| `TsgcUDPLogFile LogFile { get; set; }` | [TsgcUDPLogFile](../types/TsgcUDPLogFile.md) | Writes every datagram received and sent by the server to a plain-text log file for diagnostics. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | Controls how received-datagram, exception and lifecycle events are dispatched to the main thread. |
| `int Port { get; set; }` | `int` | Local UDP port the server listens on when Bindings is empty. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `int ReadTimeout { get; set; }` | `int` | |
| `bool UseNagle { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets library version that built this component. |
| `TsgcUDPWatchDogServer_Options WatchDog { get; set; }` | [TsgcUDPWatchDogServer_Options](../types/TsgcUDPWatchDogServer_Options.md) | Automatic listener-recovery monitor that restarts the server after unexpected shutdowns or missed heartbeats. |
| `int WriteTimeout { get; set; }` | `int` | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBeforeWatchDog` | [TsgcUDPOnBeforeWatchDogEvent](../types/TsgcUDPOnBeforeWatchDogEvent.md) | Fires before each WatchDog cycle so the application can inspect state and optionally suppress the automatic restart. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDTLSVerifyPeer` | [TsgcUDPDTLSVerifyPeerEvent](../types/TsgcUDPDTLSVerifyPeerEvent.md) | Fires during the DTLS handshake so the server can inspect and accept or reject the client certificate. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnShutdown` | `EventHandler` | Fires once the UDP listener has stopped and no further datagrams will be accepted. |
| `OnStartup` | `EventHandler` | Fires once the UDP listener is bound and ready to accept datagrams. |
| `OnUDPException` | [TsgcUDPExceptionEvent](../types/TsgcUDPExceptionEvent.md) | Fires when the UDP listener thread catches an unhandled exception while receiving or sending datagrams. |
| `OnUDPRead` | [TsgcUDPReadEvent](../types/TsgcUDPReadEvent.md) | Fires once per incoming UDP datagram, exposing the raw payload and the sender's IP/port. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddBinding(string aIPAddress, int aPort, string aName)` | `void` | Adds a new listening endpoint (IP/port) to the server without restarting the currently active bindings. |
| `void ClearDTLS()` | `void` | Discards the cached DTLS session state so the next datagram triggers a fresh DTLS handshake with every peer. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `TsgcWSBinding GetBinding(string aIPAddress, int aPort)` | [TsgcWSBinding](../types/TsgcWSBinding.md) | |
| `void LeaveCS()` | `void` | |
| `void QueueClear()` | `void` | |
| `void ReStart()` | `void` | Stops and then restarts the server from a secondary thread, useful after changing bindings or ports at runtime. |
| `bool RemoveBinding(string aIPAddress, int aPort)` | `bool` | Removes the listening endpoint matching the given IP/port and closes its socket without stopping the server. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Start()` | `void` | Starts the server from a secondary thread so the calling thread is not blocked while bindings are opened. |
| `void Stop()` | `void` | Stops the server from a secondary thread so the calling thread is not blocked while the listener is torn down. |
| `void WriteData(string aIPAddress, int aPort, string aValue)` | `void` | Sends a single UDP datagram from the server to a specific peer address and port, optionally from a chosen local binding. |
| `void WriteData(string aIPAddress, int aPort, byte[] aValue)` | `void` | Sends a single UDP datagram from the server to a specific peer address and port, optionally from a chosen local binding. |
| `void WriteData(string aSourceIP, int aSourcePort, string aIPAddress, int aPort, string aValue)` | `void` | Sends a single UDP datagram from the server to a specific peer address and port, optionally from a chosen local binding. |
| `void WriteData(string aSourceIP, int aSourcePort, string aIPAddress, int aPort, byte[] aValue)` | `void` | Sends a single UDP datagram from the server to a specific peer address and port, optionally from a chosen local binding. |

## Method details

### AddBinding

Adds a new listening endpoint (IP/port) to the server without restarting the currently active bindings.

```csharp
void AddBinding(string aIPAddress, int aPort, string aName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIPAddress` | `string` | Local IPv4/IPv6 address to bind to. Use an empty string, 0.0.0.0 or :: to bind every interface. |
| `aPort` | `int` | Local UDP port number (1 to 65535). Use 0 to request an ephemeral port from the OS. |
| `aName` | `string` | Optional friendly name used by the custom Indy build to label the listener thread; pass an empty string to accept the default. |

**Remarks**

AddBinding adds a new entry to Bindings, allocates its datagram socket, binds the socket and spawns the listener thread without stopping any other binding already served by the component. This allows the server to start listening on an additional IP/port at runtime (for example to bring up both IPv4 and IPv6 endpoints, or to add a new interface when it becomes available). If a binding with the same IP and port already exists it is returned unchanged and no new socket is opened. The method requires Indy 10.2 or later and raises an exception on older versions.

### ClearDTLS

Discards the cached DTLS session state so the next datagram triggers a fresh DTLS handshake with every peer.

```csharp
void ClearDTLS();
```

**Remarks**

After the first encrypted datagram is exchanged with each client, the server caches the negotiated DTLS session keys per peer and reuses them for subsequent traffic. Call ClearDTLS to force the server to forget every cached session so the next incoming or outgoing datagram triggers a new handshake; this is required after modifying DTLSOptions (certificates, verification flags, OpenSSL API version). Stop also calls ClearDTLS internally. The method has no effect when DTLS is False and is safe to call at any time.

### ReStart

Stops and then restarts the server from a secondary thread, useful after changing bindings or ports at runtime.

```csharp
void ReStart();
```

**Remarks**

ReStart chains a Stop followed by a Start inside an internal worker thread, so the caller is not blocked while the listener is closed and reopened. It is the recommended way to apply configuration changes that require the server to re-bind its sockets at runtime, for example after editing Port, Bindings or DTLSOptions. The OnShutdown event fires once the old listener stops, and OnStartup fires again once the new listener is accepting datagrams. The internal WatchDog uses ReStart to recover from monitor timeouts.

### RemoveBinding

Removes the listening endpoint matching the given IP/port and closes its socket without stopping the server.

```csharp
bool RemoveBinding(string aIPAddress, int aPort);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIPAddress` | `string` | Local IP address of the binding to remove. Must match an IP previously passed to AddBinding (or the IP of an existing Bindings entry). |
| `aPort` | `int` | Local UDP port of the binding to remove. |

**Returns:** True when a matching binding was found and removed; False when no entry with the supplied IP and port exists. (`bool`)

**Remarks**

RemoveBinding stops the listener thread for the matching endpoint, closes the datagram socket and deletes the entry from Bindings, without affecting any other binding served by the component. It is the runtime counterpart of AddBinding and is typically used to drop a redundant interface or to rotate the listening port without calling ReStart. The method requires Indy 10.2 or later and raises an exception on older versions. If no matching binding is found the server is left unchanged and the method returns False.

### Start

Starts the server from a secondary thread so the calling thread is not blocked while bindings are opened.

```csharp
void Start();
```

**Remarks**

Start spawns an internal worker thread that sets Active := True, so the caller (typically the main UI thread) returns immediately instead of freezing while the server binds to its configured ports and initializes DTLS. The server is not guaranteed to be listening when Start returns; subscribe to OnStartup to be notified once the server is accepting datagrams. Configure Port, Host and any Bindings before calling Start. Use the Active property directly if you prefer a synchronous start that runs on the calling thread.

### Stop

Stops the server from a secondary thread so the calling thread is not blocked while the listener is torn down.

```csharp
void Stop();
```

**Remarks**

Stop spawns an internal worker thread that sets Active := False, so the caller returns immediately instead of blocking while the listener sockets are closed and any cached DTLS session is discarded. Subscribe to OnShutdown to be notified once the server has fully stopped and no further datagrams are accepted. The watchdog timer is also disabled so a stopped server will not be automatically restarted. Use the Active property directly if you prefer a synchronous shutdown that runs on the calling thread.

### WriteData

Sends a single UDP datagram from the server to a specific peer address and port, optionally from a chosen local binding.

```csharp
void WriteData(string aIPAddress, int aPort, string aValue);
void WriteData(string aIPAddress, int aPort, byte[] aValue);
void WriteData(string aSourceIP, int aSourcePort, string aIPAddress, int aPort, string aValue);
void WriteData(string aSourceIP, int aSourcePort, string aIPAddress, int aPort, byte[] aValue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPort` | `int` | Destination UDP port of the peer in the range 1 to 65535. |
| `aValue` | `string` | Text payload. Encoded as UTF-8 bytes before being transmitted. |
| `aSourceIP` | `string` | Local IP of the binding that should send the datagram. Must match an IP from Bindings. |
| `aSourcePort` | `int` | Local UDP port of the binding that should send the datagram. |

**Remarks**

Replies to (or proactively sends to) a UDP peer using the first available local binding. UDP is connectionless, so the server does not keep a persistent connection per peer: the destination address must be supplied on every call. The typical pattern is to read aIP/aPort from the Socket parameter of OnUDPRead and echo a response back. When DTLS is enabled the datagram is encrypted using the cached DTLS session for that peer.

Binary counterpart of the string overload: no character-set conversion is applied, which is convenient for serialized protocol frames, audio samples or other non-text data. Datagram size should stay below the path MTU (typically 1472 bytes on IPv4 Ethernet) to avoid IP fragmentation and lost datagrams.

Explicit-source variant used when the server listens on multiple bindings and the reply must go out through a specific interface (for example, to keep the conversation on the same IP that received the datagram). The server looks up the TIdSocketHandle whose IP and port match aSourceIP and aSourcePort and sends the datagram from that socket; if no match is found the first available binding is used as a fallback.

Explicit-source, binary-payload variant. Combines the behaviour of overloads 2 and 3: use it when the server has several bindings and the reply is a binary blob that must be sent verbatim from a specific local endpoint.

