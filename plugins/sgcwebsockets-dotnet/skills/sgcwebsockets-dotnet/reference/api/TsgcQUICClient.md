# TsgcQUICClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcQUIC

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcQUICClient is a low-level QUIC transport client (RFC 9000) that opens a QUIC connection to a server over UDP and exchanges raw bytes over QUIC streams.

**QUIC** is the transport protocol standardised in **RFC 9000**, with its TLS integration in **RFC 9001** and its loss detection and congestion control in **RFC 9002**. It is the transport HTTP/3 runs on. Compared with TCP plus TLS it changes four things that matter to an application:

- **It runs over UDP.** QUIC lives in user space on top of UDP datagrams, so it does not depend on the operating system TCP stack and can be deployed without kernel changes. The trade-off is that a network which blocks or rate-limits UDP will block QUIC.
- **TLS 1.3 is built in, not layered on.** There is no such thing as an unencrypted QUIC connection: the handshake is part of the transport, and even most of the packet header is protected. This also collapses the round trips, a fresh connection is established in 1-RTT instead of the TCP handshake followed by a separate TLS handshake.
- **Streams are multiplexed inside one connection.** A connection carries many independent streams, each ordered and flow-controlled on its own. A packet lost on one stream does not stall the others, which removes the head-of-line blocking that HTTP/2 suffers from when multiplexing over a single TCP connection. Streams can be bidirectional or unidirectional, and either side can open them.
- **Connections are identified by a connection id, not by the 4-tuple.** This is what lets QUIC survive a change of IP address or port in the protocol design.

TsgcQUICClient exposes this transport directly, as raw bytes on streams. It does **not** speak HTTP/3 or any other application protocol: use TsgcHTTP3Client when you want HTTP semantics over QUIC. Reach for TsgcQUICClient when you are carrying your own protocol over QUIC, or testing a QUIC endpoint.

**Scope worth knowing before you start.** The component is a thin client over the QUIC transport, and two of its limits surprise people:

- There is **no read path until you call EnableMultiStream**. A plain client can connect and send, but nothing it receives is reported. OnQUICStreamData is the only data-received event, and it stays inert until multi-stream mode is switched on. There is no OnQUICData on the client, unlike TsgcQUICServer.
- **ALPN is fixed to `h3`** and cannot be configured. 0-RTT resumption and connection migration are implemented in the underlying transport class but are not surfaced as properties on this component.

### The two QUIC engines

The library can drive QUIC through either of two engines. **The engine follows SSLQUICOptions.IOHandler**:

1. With `iohOpenSSL` (the default), if the OpenSSL build exports `OSSL_QUIC_client_method`, the **builtin engine** (`qmBuiltin`) is used. Here OpenSSL 3.5 or later owns the whole QUIC connection and the library drives it through the OpenSSL stream API.
2. Otherwise, if the build exports the OpenSSL 3.5 QUIC TLS API (`SSL_set_quic_tls_cbs`), the **sgc engine** (`qmCustom`) is used as the fallback. This is the pure Pascal QUIC stack in the `sgcQUIC_*` units: it builds and parses the packets itself and uses OpenSSL only to drive the TLS 1.3 handshake. If neither API is available, for example with a quictls build, initialising the connection raises an exception.
3. With `iohNativeTLS` the sgc engine is always used and the TLS 1.3 handshake runs on the native TLS engine, with session tickets, resumption and 0-RTT. The packet protection is native too, so OpenSSL is not loaded at all.

With the OpenSSL 3.5 binaries bundled with the demos `qmBuiltin` is selected. `IsOpenSSL_QUIC_Available` and `IsOpenSSL_QUIC_TLS_Available`, declared in `sgcIdSSLOpenSSLHeaders`, report which of the two OpenSSL APIs the loaded library exports. The engines compare as follows:

| Feature | qmBuiltin (OpenSSL 3.5+) | qmCustom (sgc engine) |
| --- | --- | --- |
| Connect, disconnect, send on the default stream | Yes | Yes |
| EnableMultiStream | Yes | Yes |
| OpenStream / WriteStreamData | Yes | Yes |
| OnQUICStreamData (the read path) | Yes, after EnableMultiStream | Yes, after EnableMultiStream |
| QUICOptions.Settings tuning | Mostly negotiated by OpenSSL, values not consulted | Yes, drives the Pascal stack |

See QUIC for the full engine comparison.

### Quick start

**1.** Create a **TsgcQUICClient** and set **Host** and **Port** of the QUIC server. QUIC runs over UDP, so Port is a UDP port, commonly 443.

**2.** Configure TLS through **SSLQUICOptions**. Verification is **off** by default, so turn `VerifyCertificate` on and point `RootCertFile` at your CA for anything but a throwaway test. With verification on the certificate must now also match the host you are connecting to, so a self-signed certificate, or one issued for a different name, is rejected where it used to be accepted.

**3.** Handle **OnQUICConnect**, **OnQUICDisconnect** and **OnQUICException**. Handling OnQUICException is not optional: connect failures do not raise, they are reported there, and Connect merely returns False.

**4.** Open the connection with **Connect** (blocking, returns a result) or **Start** / `Active := True` (non-blocking).

**5.** If you need to **receive** anything, call **EnableMultiStream** once connected and handle **OnQUICStreamData**. To send, use **WriteData** for the default stream, or **OpenStream** plus **WriteStreamData** for a specific one.

```csharp
oClient = new TsgcQUICClient();
oClient.Host = "www.example.com";
oClient.Port = 443;

oClient.SSLQUICOptions.VerifyCertificate = true;
oClient.SSLQUICOptions.ConnectTimeout = 10000;

oClient.OnQUICConnect += OnQUICConnectEvent;
oClient.OnQUICException += OnQUICExceptionEvent;

if (oClient.Connect())
    oClient.WriteData("Hello QUIC");
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Opens or closes the QUIC connection to the remote server. |
| `string Host { get; set; }` | `string` | IP address or DNS name of the QUIC server the client will connect to. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `int Port { get; set; }` | `int` | UDP port used to connect to the QUIC server. |
| `TsgcQUICClient_Options QUICOptions { get; set; }` | [TsgcQUICClient_Options](../types/TsgcQUICClient_Options.md) | Transport tuning for the QUIC connection, exposed through a single Settings sub-object. |
| `bool SSLQUIC { get; set; }` | `bool` | Enables the TLS 1.3 secure layer that QUIC requires. |
| `TsgcSSLQUICClient_Options SSLQUICOptions { get; set; }` | [TsgcSSLQUICClient_Options](../types/TsgcSSLQUICClient_Options.md) | TLS 1.3 settings for the QUIC connection: certificates, peer verification, handshake timeout and the OpenSSL backend. |
| `string Version { get; }` | `string` | Read-only version of the sgcWebSockets library the component was built with. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnQUICConnect` | [TsgcQUICConnectEvent](../types/TsgcQUICConnectEvent.md) | Fires once the QUIC connection has been established and the client is ready to send data. |
| `OnQUICDisconnect` | [TsgcQUICDisconnectEvent](../types/TsgcQUICDisconnectEvent.md) | Fires when the QUIC connection has been closed, reporting the close code and reason. |
| `OnQUICException` | [TsgcQUICExceptionEvent](../types/TsgcQUICExceptionEvent.md) | Fires when an exception is raised on the QUIC connection so the application can handle it instead of losing it. |
| `OnQUICStreamData` | [TsgcQUICClientStreamDataEvent](../types/TsgcQUICClientStreamDataEvent.md) | Fires with the bytes read from an additional QUIC stream once multi-stream mode has been enabled. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ClearSSLQUIC()` | `void` | Releases the TLS 1.3 session and the cached secure-connection state of the QUIC connection. |
| `bool Connect(int aTimeout)` | `bool` | Opens the QUIC connection to the server and blocks until it is established or the timeout expires. |
| `bool Connected()` | `bool` | Returns whether the QUIC connection is currently established. |
| `bool Disconnect(int aTimeout)` | `bool` | Closes the QUIC connection to the server. |
| `void Dispose()` | `void` | |
| `void EnableMultiStream()` | `void` | Switches the live connection into multi-stream mode so peer-opened streams are harvested and OnQUICStreamData fires. |
| `TsgcQUICClientStream OpenStream(bool aUnidirectional)` | [TsgcQUICClientStream](../types/TsgcQUICClientStream.md) | Opens a new client-initiated QUIC stream on the active connection and returns its wrapper. |
| `void Start()` | `void` | Starts the background client thread and begins connecting without blocking. |
| `void Stop()` | `void` | Stops the background client thread and closes the connection. |
| `void WriteData(string aValue)` | `void` | Sends data to the server over the default QUIC stream. |
| `void WriteData(byte[] aValue)` | `void` | Sends data to the server over the default QUIC stream. |
| `void WriteStreamData(TsgcQUICClientStream aStream, byte[] aData)` | `void` | Writes application bytes to a specific QUIC stream opened with OpenStream. |

## Method details

### ClearSSLQUIC

Releases the TLS 1.3 session and the cached secure-connection state of the QUIC connection.

```csharp
void ClearSSLQUIC();
```

**Remarks**

ClearSSLQUIC discards the secure layer that the client keeps for the current endpoint: it deletes the cached QUIC connection held by the TLS handler and frees the associated OpenSSL objects. Use it when you want the next Connect to negotiate a completely fresh TLS 1.3 handshake instead of reusing whatever state is still cached, for example after changing SSLQUICOptions or after switching to a different Host.

Call it while the client is disconnected. It is not needed in the normal connect and disconnect cycle, the component clears the state itself when the component is destroyed.

This member is currently available in the Delphi/C++Builder implementation only. The .NET implementation builds on `System.Net.Quic`, which manages its own TLS state and exposes no equivalent.

### Connect

Opens the QUIC connection to the server and blocks until it is established or the timeout expires.

```csharp
bool Connect(int aTimeout);
```

**Returns:** True if the QUIC connection was established before the timeout expired, otherwise False. (`bool`)

**Remarks**

Connect sets Active to True, which opens the QUIC connection to Host and Port and performs the TLS 1.3 handshake, then polls until the connection is ready or `aTimeout` elapses. When it succeeds the OnQUICConnect event fires. Use Start instead when a non-blocking open is preferred.

**A False result tells you nothing about why the connection failed, and no exception escapes.** Failures are caught and reported through OnQUICException, so handle that event if you need the reason. Two timeouts are in play here and both are applied. `aTimeout` bounds the whole call, from opening the connection to it being ready to use. `SSLQUICOptions.ConnectTimeout` bounds the TLS 1.3 handshake inside it, and it is now enforced by the transport, so an unreachable server fails at the configured value, 10000 ms by default, instead of after about thirty seconds as it did before.

**Example**

```csharp
if (oClient.Connect())
  oClient.WriteData("Hello QUIC");
```

### Connected

Returns whether the QUIC connection is currently established.

```csharp
bool Connected();
```

**Returns:** True while the QUIC connection is open and ready to send data, otherwise False. (`bool`)

**Remarks**

Connected reports the live state of the QUIC connection. It returns True once the connection has been established (after OnQUICConnect has fired) and False after it has been closed (after OnQUICDisconnect). Use it to check the link before calling WriteData, or to decide whether a Connect is still needed.

**Example**

```csharp
if (!oClient.Connected())
  oClient.Connect();
oClient.WriteData("Hello QUIC");
```

### Disconnect

Closes the QUIC connection to the server.

```csharp
bool Disconnect(int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the connection to close. Defaults to 10000 (10 seconds). |

**Returns:** True if the QUIC connection was closed before the timeout expired, otherwise False. (`bool`)

**Remarks**

Disconnect closes the QUIC connection to the server and blocks until it has been closed or `aTimeout` elapses. When the connection is closed the OnQUICDisconnect event fires. Use Stop instead when a non-blocking close is preferred. Setting Active to `False` performs the equivalent close through the property.

**Upgrading.** In earlier builds this contract did not hold in practice. The close went through an internal wait for a reply the server was under no obligation to send, so the call blocked instead of returning and reported failure even after a clean close. It now returns as described above, and True means the connection really was closed within `aTimeout`.

**Example**

```csharp
oClient.Disconnect();
```

### EnableMultiStream

Switches the live connection into multi-stream mode so peer-opened streams are harvested and OnQUICStreamData fires.

```csharp
void EnableMultiStream();
```

**Remarks**

By default a QUIC client keeps a single default stream and has no read path at all. EnableMultiStream turns that around: it applies the OpenSSL incoming-stream accept policy to the connection and wires the stream-data callback, so that streams opened by the peer are harvested and every block of bytes read is reported through OnQUICStreamData. **Calling it is a precondition for receiving anything**, and for making OpenStream and WriteStreamData useful.

Call it **after the connection has been established**, for example inside the OnQUICConnect handler or straight after a successful Connect. It is silently ignored when there is no live connection, when SSLQUIC is False, or when the underlying UDP client has not been created yet, so calling it too early does nothing and reports no error.

The method works on both QUIC engines. On the builtin OpenSSL QUIC engine (`qmBuiltin`) it uses the OpenSSL stream API, and on the sgc engine (`qmCustom`) the streams are handled by the Pascal QUIC stack. See TsgcQUICClient for how the engine is selected.

This member is currently available in the Delphi/C++Builder implementation only. The .NET implementation opens exactly one bidirectional stream per connection and exposes no multi-stream API.

### OpenStream

Opens a new client-initiated QUIC stream on the active connection and returns its wrapper.

```csharp
TsgcQUICClientStream OpenStream(bool aUnidirectional);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUnidirectional` | `bool` | When True opens a unidirectional stream, which the client can only write to. When False (the default) opens a bidirectional stream, which can carry data in both directions. |

**Returns:** The wrapper for the newly opened stream, or `nil` when the stream could not be opened. (`TsgcQUICClientStream`)

**Remarks**

OpenStream creates a new client-initiated stream on the live connection and returns a `TsgcQUICClientStream` wrapper exposing `StreamId`, `Unidirectional` and `Incoming`. Pass the wrapper to WriteStreamData to send over it. Data that arrives back on the stream is reported through OnQUICStreamData, matched by `StreamId`.

**Always check the result for `nil`.** The method returns `nil` rather than raising when there is no live connection, when SSLQUIC is False, or when OpenSSL refuses to create the stream, for instance because the peer's stream limit has been reached.

Call EnableMultiStream first, on the established connection. Without it the connection is not in multi-stream mode and nothing read back on the stream is reported.

The returned wrapper is owned by the connection and is freed with it, do not free it yourself. Each QUIC stream is independently ordered, so a lost packet on one stream does not stall the others, which is the head-of-line blocking that HTTP/2 over TCP suffers from.

This member is currently available in the Delphi/C++Builder implementation only, and it requires the builtin OpenSSL QUIC engine.

### Start

Starts the background client thread and begins connecting without blocking.

```csharp
void Start();
```

**Remarks**

Start launches the client on a background thread and begins opening the QUIC connection to Host and Port without blocking the caller. The connection result is reported asynchronously through OnQUICConnect and OnQUICException. This is the non-blocking counterpart of Connect; setting Active to `True` performs the equivalent start through the property. Call Stop to shut the thread down.

**Example**

```csharp
oClient = new TsgcQUICClient();
oClient.Host = "www.example.com";
oClient.Port = 443;
oClient.Start();
```

### Stop

Stops the background client thread and closes the connection.

```csharp
void Stop();
```

**Remarks**

Stop shuts down the background thread started by Start and closes the QUIC connection. When the connection closes the OnQUICDisconnect event fires. This is the non-blocking counterpart of Disconnect; setting Active to `False` performs the equivalent stop through the property.

**Example**

```csharp
oClient.Stop();
```

### WriteData

Sends data to the server over the default QUIC stream.

```csharp
void WriteData(string aValue);
void WriteData(byte[] aValue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aValue` | `string` | Raw bytes to send to the server over the default QUIC stream. |

**Remarks**

Writes the bytes to the default QUIC stream of the active connection. Use this overload when you already hold raw bytes, or when you need an encoding other than UTF-8. Call it once the connection is open, for example from the OnQUICConnect handler or after Connect has returned True.

The call is silently ignored when there is no live connection, so it reports no error if you write too early. It returns as soon as the bytes have been handed to the QUIC stream and does not wait for a reply, so a server that answers nothing no longer leaves the call blocked. In .NET a `null` array is treated as empty and write errors are routed to OnQUICException.

Encodes the text as **UTF-8** and writes it to the default QUIC stream of the active connection. This is the overload to use when you are sending text and UTF-8 is what you want on the wire. Reach for the `TBytes` overload when you have raw bytes, or when the payload must be encoded some other way. Call it once the connection is open, for example from the OnQUICConnect handler or after Connect has returned True.

The call is silently ignored when there is no live connection, so it reports no error if you write too early. It returns as soon as the text has been handed to the QUIC stream and does not wait for a reply, so a server that answers nothing no longer leaves the call blocked. In .NET a `null` value is treated as an empty string.

To send over a stream you opened with OpenStream rather than the default one, use WriteStreamData.

**Example**

```csharp
oClient.WriteData(Encoding.UTF8.GetBytes("Hello QUIC"));
```

```csharp
oClient.WriteData("Hello QUIC");
```

### WriteStreamData

Writes application bytes to a specific QUIC stream opened with OpenStream.

```csharp
void WriteStreamData(TsgcQUICClientStream aStream, byte[] aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStream` | `TsgcQUICClientStream` | The target stream, previously returned by OpenStream or received through OnQUICStreamData. Must not be a unidirectional stream opened by the peer, which the client cannot write to. |
| `aData` | `byte[]` | Raw bytes to send over the stream. |

**Remarks**

WriteStreamData sends the supplied bytes over one specific QUIC stream instead of the default one. The call is silently ignored when there is no live connection or when SSLQUIC is False, so it reports no error if you call it before connecting.

Open the stream with OpenStream on an established connection, having called EnableMultiStream first. QUIC delivers each stream in order and independently of the others, so a lost packet on one stream does not delay the rest. QUIC does not preserve application message boundaries, so if your protocol needs framing you must add it yourself, the peer may read your bytes back in different sized chunks.

To send over the default stream instead, use WriteData.

This member is currently available in the Delphi/C++Builder implementation only, and it requires the builtin OpenSSL QUIC engine.

