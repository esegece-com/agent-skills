# TsgcUDPServer

unit: sgcP2P
Edition: Professional

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcUDPServer implements the UDP Server based on Indy library.

TsgcUDPServer implements the UDP Server based on Indy library.

UDP it's a connection less protocol where there is no assurance that message sent arrive to the destination but opposite to TCP protocol, it's much faster.

**1.** Drop a **TsgcUDPServer** component onto the form

**2.** Set the listening **Port**.

```pascal
    oClient := TsgcUDPServer.Create(nil);
    oClient.Port := 80;
```

```cpp
    oClient = new TsgcUDPServer();
    oClient->Port = 80;
```

**3.** To **start** the server, set the property **Active = true**.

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
function GetBinding(const aIPAddress: string; aPort: Integer): TIdSocketHandle;
procedure Start;
procedure Stop;
procedure ReStart;
procedure WriteData(const aIP: string; aPort: Word; const aValue: string);
procedure WriteData(const aIP: string; aPort: Word; const aBytes: TBytes);
procedure WriteData(const aSourceIP: string; const aSourcePort: Word; const aIP: string; aPort: Word; const aValue: string);
procedure WriteData(const aSourceIP: string; const aSourcePort: Word; const aIP: string; aPort: Word; const aBytes: TBytes);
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
void __fastcall WriteData(const UnicodeString aIP, unsigned short aPort, const System::DynamicArray<System::Byte> aBytes);
void __fastcall WriteData(const UnicodeString aSourceIP, const unsigned short aSourcePort, const UnicodeString aIP, unsigned short aPort, const UnicodeString aValue);
void __fastcall WriteData(const UnicodeString aSourceIP, const unsigned short aSourcePort, const UnicodeString aIP, unsigned short aPort, const System::DynamicArray<System::Byte> aBytes);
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

## Method details

### ClearDTLS

Discards the cached DTLS session state so the next datagram triggers a fresh DTLS handshake with every peer.

```pascal
procedure ClearDTLS;
```

```cpp
void __fastcall ClearDTLS();
```

**Remarks**

After the first encrypted datagram is exchanged with each client, the server caches the negotiated DTLS session keys per peer and reuses them for subsequent traffic. Call ClearDTLS to force the server to forget every cached session so the next incoming or outgoing datagram triggers a new handshake; this is required after modifying DTLSOptions (certificates, verification flags, OpenSSL API version). Stop also calls ClearDTLS internally. The method has no effect when DTLS is False and is safe to call at any time.

**Example**

```pascal
oServer.DTLSOptions.CertFile := 'new-server.pem';
oServer.DTLSOptions.KeyFile := 'new-server.key';
oServer.ClearDTLS;
```

### AddBinding

Adds a new listening endpoint (IP/port) to the server without restarting the currently active bindings.

```pascal
function AddBinding(const aIPAddress: string; aPort: Integer; const aName: string = ''): TIdSocketHandle;
```

```cpp
TIdSocketHandle * __fastcall AddBinding(const UnicodeString aIPAddress, int aPort, const UnicodeString aName = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIPAddress` | `const string` | Local IPv4/IPv6 address to bind to. Use an empty string, 0.0.0.0 or :: to bind every interface. |
| `aPort` | `Integer` | Local UDP port number (1 to 65535). Use 0 to request an ephemeral port from the OS. |
| `aName` | `const string` | Optional friendly name used by the custom Indy build to label the listener thread; pass an empty string to accept the default. |

**Returns:** The newly created TIdSocketHandle (or the existing one if an entry for aIPAddress/aPort already exists). The handle is owned by the Bindings collection and must not be freed by the caller. (`TIdSocketHandle`)

**Remarks**

AddBinding adds a new entry to Bindings, allocates its datagram socket, binds the socket and spawns the listener thread without stopping any other binding already served by the component. This allows the server to start listening on an additional IP/port at runtime (for example to bring up both IPv4 and IPv6 endpoints, or to add a new interface when it becomes available). If a binding with the same IP and port already exists it is returned unchanged and no new socket is opened. The method requires Indy 10.2 or later and raises an exception on older versions.

**Example**

```pascal
oServer.AddBinding('0.0.0.0', 5000);
oServer.AddBinding('::', 5000);
```

### RemoveBinding

Removes the listening endpoint matching the given IP/port and closes its socket without stopping the server.

```pascal
function RemoveBinding(const aIPAddress: string; aPort: Integer): Boolean;
```

```cpp
bool __fastcall RemoveBinding(const UnicodeString aIPAddress, int aPort);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIPAddress` | `const string` | Local IP address of the binding to remove. Must match an IP previously passed to AddBinding (or the IP of an existing Bindings entry). |
| `aPort` | `Integer` | Local UDP port of the binding to remove. |

**Returns:** True when a matching binding was found and removed; False when no entry with the supplied IP and port exists. (`Boolean`)

**Remarks**

RemoveBinding stops the listener thread for the matching endpoint, closes the datagram socket and deletes the entry from Bindings, without affecting any other binding served by the component. It is the runtime counterpart of AddBinding and is typically used to drop a redundant interface or to rotate the listening port without calling ReStart. The method requires Indy 10.2 or later and raises an exception on older versions. If no matching binding is found the server is left unchanged and the method returns False.

**Example**

```pascal
if not oServer.RemoveBinding('0.0.0.0', 5000) then
  ShowMessage('Binding not found');
```

### Start

Starts the server from a secondary thread so the calling thread is not blocked while bindings are opened.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Start spawns an internal worker thread that sets Active := True, so the caller (typically the main UI thread) returns immediately instead of freezing while the server binds to its configured ports and initializes DTLS. The server is not guaranteed to be listening when Start returns; subscribe to OnStartup to be notified once the server is accepting datagrams. Configure Port, Host and any Bindings before calling Start. Use the Active property directly if you prefer a synchronous start that runs on the calling thread.

**Example**

```pascal
oServer := TsgcUDPServer.Create(nil);
oServer.Port := 5000;
oServer.Start;
```

### Stop

Stops the server from a secondary thread so the calling thread is not blocked while the listener is torn down.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Stop spawns an internal worker thread that sets Active := False, so the caller returns immediately instead of blocking while the listener sockets are closed and any cached DTLS session is discarded. Subscribe to OnShutdown to be notified once the server has fully stopped and no further datagrams are accepted. The watchdog timer is also disabled so a stopped server will not be automatically restarted. Use the Active property directly if you prefer a synchronous shutdown that runs on the calling thread.

**Example**

```pascal
oServer.Stop;
```

### ReStart

Stops and then restarts the server from a secondary thread, useful after changing bindings or ports at runtime.

```pascal
procedure ReStart;
```

```cpp
void __fastcall ReStart();
```

**Remarks**

ReStart chains a Stop followed by a Start inside an internal worker thread, so the caller is not blocked while the listener is closed and reopened. It is the recommended way to apply configuration changes that require the server to re-bind its sockets at runtime, for example after editing Port, Bindings or DTLSOptions. The OnShutdown event fires once the old listener stops, and OnStartup fires again once the new listener is accepting datagrams. The internal WatchDog uses ReStart to recover from monitor timeouts.

**Example**

```pascal
oServer.Port := 6000;
oServer.ReStart;
```

### WriteData

Sends a single UDP datagram from the server to a specific peer address and port, optionally from a chosen local binding.

```pascal
procedure WriteData(const aIP: string; aPort: Word; const aValue: string);
procedure WriteData(const aIP: string; aPort: Word; const aBytes: TBytes);
procedure WriteData(const aSourceIP: string; const aSourcePort: Word; const aIP: string; aPort: Word; const aValue: string);
procedure WriteData(const aSourceIP: string; const aSourcePort: Word; const aIP: string; aPort: Word; const aBytes: TBytes);
```

```cpp
void __fastcall WriteData(const UnicodeString aIP, unsigned short aPort, const UnicodeString aValue);
void __fastcall WriteData(const UnicodeString aIP, unsigned short aPort, const System::DynamicArray<System::Byte> aBytes);
void __fastcall WriteData(const UnicodeString aSourceIP, const unsigned short aSourcePort, const UnicodeString aIP, unsigned short aPort, const UnicodeString aValue);
void __fastcall WriteData(const UnicodeString aSourceIP, const unsigned short aSourcePort, const UnicodeString aIP, unsigned short aPort, const System::DynamicArray<System::Byte> aBytes);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | Destination IPv4/IPv6 address of the peer (typically the PeerIP reported by OnUDPRead). |
| `aPort` | `Word` | Destination UDP port of the peer in the range 1 to 65535. |
| `aValue` | `const string` | Text payload. Encoded as UTF-8 bytes before being transmitted. |
| `aBytes` | `const TBytes` | Raw binary payload sent verbatim inside the UDP datagram. |
| `aSourceIP` | `const string` | Local IP of the binding that should send the datagram. Must match an IP from Bindings. |
| `aSourcePort` | `const Word` | Local UDP port of the binding that should send the datagram. |

**Remarks**

Replies to (or proactively sends to) a UDP peer using the first available local binding. UDP is connectionless, so the server does not keep a persistent connection per peer: the destination address must be supplied on every call. The typical pattern is to read aIP/aPort from the Socket parameter of OnUDPRead and echo a response back. When DTLS is enabled the datagram is encrypted using the cached DTLS session for that peer.

Binary counterpart of the string overload: no character-set conversion is applied, which is convenient for serialized protocol frames, audio samples or other non-text data. Datagram size should stay below the path MTU (typically 1472 bytes on IPv4 Ethernet) to avoid IP fragmentation and lost datagrams.

Explicit-source variant used when the server listens on multiple bindings and the reply must go out through a specific interface (for example, to keep the conversation on the same IP that received the datagram). The server looks up the TIdSocketHandle whose IP and port match aSourceIP and aSourcePort and sends the datagram from that socket; if no match is found the first available binding is used as a fallback.

Explicit-source, binary-payload variant. Combines the behaviour of overloads 2 and 3: use it when the server has several bindings and the reply is a binary blob that must be sent verbatim from a specific local endpoint.

**Example**

```pascal
procedure TForm1.oServerUDPRead(Sender: TObject; Socket: TsgcUDPSocket;
  Bytes: TsgcBytes);
begin
  oServer.WriteData(Socket.PeerIP, Socket.PeerPort, 'ack');
end;
```

```pascal
var vBytes: TBytes;
begin
  vBytes := TEncoding.UTF8.GetBytes('pong');
  oServer.WriteData('192.168.1.10', 5000, vBytes);
end;
```

```pascal
procedure TForm1.oServerUDPRead(Sender: TObject; Socket: TsgcUDPSocket;
  Bytes: TsgcBytes);
begin
  oServer.WriteData(Socket.LocalIP, Socket.LocalPort,
    Socket.PeerIP, Socket.PeerPort, 'ack');
end;
```

```pascal
var vBytes: TBytes;
begin
  vBytes := TEncoding.UTF8.GetBytes('pong');
  oServer.WriteData('192.168.1.10', 5000, '192.168.1.20', 6000, vBytes);
end;
```

